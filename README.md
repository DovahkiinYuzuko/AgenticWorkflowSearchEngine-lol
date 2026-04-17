# Project: えーじぇんてぃっくわーくふろーさーちえんじん（笑） / Agentic Workflow Search Engine lol

> Status: Concept / architecture draft. Not implemented yet.  

日本語
> 現在は構想・設計段階であり、実装は未着手です。
> 本リポジトリは、「意味ドリフト」をプロンプト調整ではなく構造設計の問題として扱い、その抑制を目指すアーキテクチャ案です。
この発想に興味を持ち、実装・検証・改善に挑戦してくださるコントリビューターを歓迎します。

English
> I've done the thinking part. Now I'm looking for a slightly unhinged implementer who wants to turn this drift-killer into something real.
If the idea clicks with you, feel free to build on it, challenge it, fork it, or make it actually work.


## 目次/INDEX

  - **[日本語](#日本語)**
  - **[English(AI translation)](#english)**

---

## 日本語

## 1. コンセプト / Core Philosophy
本プロジェクトは、「検索エンジンの代替」ではなく、API依存の不安定化リスクやスクレイピングを取り巻く制約の増大を前提とした、「検索という行為そのものの再定義」を目指すローカルLLM特化型のワークフローアーキテクチャです。

直接的なパースや高頻度クロールに比べてサイト運営者への負荷を抑えるため、ブラウザの「可視状態」をPDF経由で取得し、OCRで中間表現へ変換するアプローチを採用しています。

### 本設計の最重要要素：意味ドリフト（Meaning Drift）の構造的排除
LLMを用いたワークフローにおいて、工程が長くなるほど初期の意図が変質する「意味ドリフト」は致命的です。本プロジェクトでは、セッションの分離を単なる安全装置ではなく「OSレベルの仕様」として組み込んでいます。
各工程は完全に独立したセッションとして実行され、初発クエリは全ステップで再注入されます。これにより、意図の変質を根本から断ち、出力の整合性維持を構造的に優先しています。

---

## 2. 特徴 / Key Features
* **脱スクレイピング:** サイトを直接パースせず、ブラウザレンダリング後の状態をPDFとしてキャプチャします。
* **ローカルLLM時代の生存戦略:** `llama-cpp-python`をベースに、モデルを並列に抱え込まず、工程ごとに逐次ロード（Sequential Execution）して役割を切り替える構造を採用しています。
* **低要件動作の優先:** 速度よりも安定性と低要件での動作を優先し、Q4KM等の量子化モデルを用いることで、VRAM 6GBクラスのGPUでもフル機能が動作します。
* **コンテキストの純度維持:** 中間成果物の責務を固定し、前の工程の不要な文脈が次工程に影響しない設計です。

---

## 3. ワークフロー / Sequence of Operations
各ステップは独立したセッションとして実行され、常に初発クエリを検証基準として再注入・照合します。

1.  **意図分解 (Query Generation):** Gemma 4 E2Bを用い、ユーザーの入力を検索キーワード群に分解。元のユーザー文を「核」として保持します。
2.  **ブラウザ操作:** 検索ワードを元にブラウザを自動起動し、該当サイトへアクセスします。
3.  **PDFキャプチャ:** ページをPDFとして一時保存し、人間と同等の閲覧状態をデータ化します。
4.  **OCR変換:** GLM-OCRにより、PDFから構造化テキストまたはJSONライクな中間表現を抽出します。
5.  **チャンク化・ベクトル化:** EmbeddingGemmaを用いて、抽出テキストを検索可能な単位へ分割し、埋め込みを生成します。
6.  **中間保存:** 後続工程向けに、処理されたデータをmdまたはtxt形式で保存します。
7.  **要約・整理 (Synthesis):** 初発クエリを参照しながら、Gemma 4 E4Bがベクトル化・整理された情報から要点を統合します。
8.  **最終レポート執筆:** 整理された情報を元に、Gemma 4 E4Bが人間向けの最終回答を生成します。

---

## 4. プロジェクト構造 / Directory Structure
* `main.py`: 逐次処理のオーケストレーションを司ります。
* `models_manager.py`: モデルのロード・アンロードおよび推論の管理を行います。
* `models_config.yaml`: 使用モデルのパス、量子化設定、役割（Role）を定義します。
* `user_setting.py`: 検索範囲、保存先、ブラウザ挙動などを設定します。
* `installer`: 起動時に必要なライブラリ等の環境構築スクリプトです。

---

## 5. モデル設定例 / Configuration (`models_config.yaml`)
モデルの役割を明確に分担し、ユーザーが環境に合わせてモデルを差し替えられる柔軟な設計です。量子化モデル（Q4等）の利用を想定しています。

```yaml
name: えーじぇんてぃっくわーくふろーさーちえんじん（笑）
version: 1.0.0

models:
  - name: Gemma 4 E2B
    path: ./models/gemma-4-e2b-q4km.gguf
    roles:
      - query_gen    # 高速な検索ワード生成
      
  - name: Gemma 4 E4B
    path: ./models/gemma-4-e4b-q4km.gguf
    roles:
      - thinker      # 深層思考・情報の統合
      - writer       # 最終レポートの執筆

  - name: GLM-OCR
    path: ./models/glm-ocr-v2.gguf
    roles:
      - ocr          # PDFからのテキスト・レイアウト抽出

  - name: EmbeddingGemma
    path: ./models/embedding-gemma.gguf
    roles:
      - embed        # 知識のベクトル化
```

---

## 6. システム要件 / System Requirements
* **実行環境:** `llama-cpp-python` が動作する環境（Windows / Linux / Mac）。
* **ハードウェア:** * **最小VRAM: 6GB**（例: RTX 3060 Laptop 等での動作確認済み）。
    * 逐次ロード方式を採用しているため、単体で最大のモデル（Gemma 4 E4B Q4KM 等）がVRAMに収まれば動作可能です。
    * CPU fallbackも可能ですが、推論速度に影響します。
* **依存関係:** `requirements.txt` によるPythonライブラリのインストールが必要です。

---

## 7. 設計思想の補足
本エンジンは、単一のツールとしての完成度よりも、既存のワークフローに組み込める「検索モジュール」としての汎用性を重視しています。ブラウザ上の可視情報をPDFとして取得し、LLMで再構成するプロセスは、ウェブ情報の透明性とローカル環境における自律性を守るための実戦的なアプローチです。

---
## English
## 1. Concept / Core Philosophy

This project is not meant to be a "replacement for search engines."
Rather, it is a workflow architecture specialized for local LLMs, built around the idea of redefining the act of search itself under conditions where API dependence is increasingly unstable and the environment around scraping is becoming more restrictive.

To reduce the burden on site operators compared with direct parsing or high-frequency crawling, this project adopts an approach in which the browser-rendered visible state is captured as a PDF and then converted into an intermediate representation through OCR.

Most Important Design Principle: Structural Elimination of Meaning Drift

In LLM-based workflows, meaning drift—where the original intent gradually changes as the pipeline becomes longer—is a critical failure mode.
In this project, session isolation is not treated merely as a safety mechanism, but as a first-class architectural rule.

Each stage is executed as a fully independent session, and the original query is re-injected into every step.
This is intended to prevent deviation from the original intent at the structural level and to prioritize output consistency by design.

## 2. Key Features

- Anti-scraping approach: Instead of directly parsing websites, the system captures the browser-rendered state as a PDF.
- A survival strategy for the local LLM era: Built on llama-cpp-python, the system avoids keeping multiple models loaded in parallel. Instead, it uses sequential execution, loading models stage by stage and switching roles as needed.
- Prioritizing low-requirement operation: Stability and low hardware requirements are prioritized over speed. By using quantized models such as Q4KM, the full workflow can run even on GPUs with around 6GB of VRAM.
- Preserving context hygiene: The responsibility of each intermediate artifact is fixed so that unnecessary context from earlier stages does not contaminate later ones.

## 3. Workflow / Sequence of Operations

Each step is executed as an independent session, with the original query always re-injected and checked as the validation baseline.

1. Intent Decomposition (Query Generation):
   Using Gemma 4 E2B, the user input is decomposed into a set of search keywords, while the original user text is preserved as the "core."

2. Browser Operation:
   The browser is automatically launched based on the generated search terms and navigates to the relevant sites.

3. PDF Capture:
   The page is temporarily saved as a PDF, turning a human-equivalent viewing state into data.

4. OCR Conversion:
   GLM-OCR extracts structured text or a JSON-like intermediate representation from the PDF.

5. Chunking and Vectorization:
   Using EmbeddingGemma, the extracted text is split into searchable units and converted into embeddings.

6. Intermediate Storage:
   The processed data is saved in md or txt format for downstream stages.

7. Summarization and Organization (Synthesis):
   While referencing the original query, Gemma 4 E4B integrates the key points from the vectorized and organized information.

8. Final Report Writing:
   Based on the organized information, Gemma 4 E4B generates the final human-readable response.

## 4. Project Structure / Directory Structure

- main.py: Orchestrates the sequential processing pipeline.
- models_manager.py: Manages model loading, unloading, and inference.
- models_config.yaml: Defines model paths, quantization settings, and assigned roles.
- user_setting.py: Configures search scope, save destinations, browser behavior, and related settings.
- installer: Contains environment setup scripts for required libraries and startup dependencies.

## 5. Example Model Configuration / models_config.yaml

The design clearly separates model responsibilities while allowing users to swap models according to their environment.
Quantized models such as Q4 are assumed.

```yaml
name: Agentic Workflow Search Engine lol
version: 1.0.0

models:
  - name: Gemma 4 E2B
    path: ./models/gemma-4-e2b-q4km.gguf
    roles:
      - query_gen    # Fast search keyword generation

  - name: Gemma 4 E4B
    path: ./models/gemma-4-e4b-q4km.gguf
    roles:
      - thinker      # Deep reasoning and information integration
      - writer       # Final report writing

  - name: GLM-OCR
    path: ./models/glm-ocr-v2.gguf
    roles:
      - ocr          # Text and layout extraction from PDFs

  - name: EmbeddingGemma
    path: ./models/embedding-gemma.gguf
    roles:
      - embed        # Knowledge vectorization
```

## 6. System Requirements

- Runtime environment: Any environment capable of running llama-cpp-python (Windows / Linux / Mac).
- Hardware:
  - Minimum VRAM: 6GB (for example, verified on systems such as an RTX 3060 Laptop).
  - Because the system uses sequential loading, it can run as long as the largest single model (such as Gemma 4 E4B Q4KM) fits into VRAM.
  - CPU fallback is also possible, though inference speed will be affected.
- Dependencies: Python libraries listed in requirements.txt must be installed.

## 7. Additional Notes on the Design Philosophy

This engine prioritizes versatility as a search module that can be integrated into existing workflows, rather than completeness as a standalone tool.

The process of acquiring browser-visible information as PDF and reconstructing it through LLMs is intended as a practical approach for preserving both the transparency of web information and autonomy within local environments.

---
