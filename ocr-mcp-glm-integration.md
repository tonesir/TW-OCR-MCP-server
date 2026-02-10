# OCR-MCP + GLM-OCR 三引擎中文合約 OCR 整合計畫

## Context

### Original Request
用戶有一台 Windows + GPU 主機跑 Ollama（含 DeepSeek OCR / GLM OCR），想針對掃描版 PDF 中文合約做高品質 OCR + 版面結構化。經研究後決定以開源的 `ocr-mcp`（FastMCP server）為基礎，擴充 GLM-OCR backend，形成三引擎混合 OCR 管線。

### Interview Summary
**Key Discussions**:
- 用途：掃描 PDF 合約（中文為主，可能含部分英文法律用語）
- 三引擎：PP-OCRv5（逐字辨識）+ GLM-OCR（版面分析 + 結構化）+ DeepSeek-OCR（語義補強）
- GLM-OCR 整合方式：使用官方 Python SDK（`pip install glm-ocr`），包含完整 PP-DocLayout-V3 版面分析
- PP-OCRv5 語言：改為可配置，預設中文
- 三引擎協作：各司其職模式
- 輸出：OCR + 版面結構化，暫不做合約欄位抽取
- 測試：手動驗證（實際合約 PDF）

**Research Findings**:
- ocr-mcp 使用 `OCRBackend` base class + `BackendManager` 註冊模式
- GLM-OCR 官方 SDK 整合 PP-DocLayout-V3 做兩階段管線（版面分析 → 並行辨識）
- PP-OCRv5 在 ocr-mcp 中寫死 `lang="en"`，需修正為可配置
- DeepSeek-OCR 使用 HuggingFace PyTorch（~7GB），不走 Ollama
- `_detect_language()` 寫死回傳 `"en"`，無實際語言偵測
- ocr-mcp 的 `select_backend()` 只選一個引擎，無 cascade 概念

### Metis Review
**Identified Gaps** (addressed):
1. GLM-OCR via Ollama 無 PP-DocLayout-V3 → 改用官方 SDK
2. PP-OCRv5 寫死英文 → 改為可配置語言參數
3. DeepSeek-OCR 架構誤解 → 維持 HuggingFace，不改
4. 無 cascade/pipeline 概念 → 新增「chinese-pipeline」模式
5. GPU VRAM 潛在衝突 → 序列化處理，不同時載入多模型

---

## Work Objectives

### Core Objective
在 ocr-mcp 中新增 GLM-OCR 作為第八個 OCR backend（透過官方 SDK），修正 PP-OCRv5 中文支援，並建立三引擎協作的「chinese-pipeline」模式，讓掃描 PDF 中文合約能自動走「PP-OCRv5 抽文字 → GLM-OCR 版面結構化 → DeepSeek-OCR 語義補強」的管線。

### Concrete Deliverables
- `src/ocr_mcp/backends/glm_ocr_backend.py` — 新的 GLM-OCR backend
- `src/ocr_mcp/backends/ppocr_backend.py` — 修正語言可配置
- `src/ocr_mcp/core/backend_manager.py` — 註冊 GLM-OCR + 新增 `chinese_pipeline()` 方法
- `src/ocr_mcp/core/config.py` — 新增 GLM-OCR SDK 相關配置
- `src/ocr_mcp/core/backend_optimizer.py` — 新增 GLM-OCR 效能 profile

### Definition of Done
- [ ] `glm-ocr` 出現在 `get_available_backends()` 清單中
- [ ] PP-OCRv5 可辨識中文合約文字（非亂碼）
- [ ] GLM-OCR 可輸出版面結構化 Markdown
- [ ] `chinese-pipeline` 模式可依序呼叫三引擎並合併結果
- [ ] 用實際中文合約 PDF 跑通全流程

### Must Have
- GLM-OCR backend 完整實作（is_available / load_model / process_document / get_capabilities）
- PP-OCRv5 中文支援
- 三引擎序列化處理（避免 VRAM 衝突）
- 錯誤處理：GLM-OCR SDK 不可用時優雅降級

### Must NOT Have (Guardrails)
- ❌ 不修改任何現有 backend 檔案（除 ppocr_backend.py 語言修正）
- ❌ 不做合約欄位抽取邏輯
- ❌ 不建立泛用 pipeline DSL 框架
- ❌ 不改變 FastMCP tool API 介面
- ❌ 不修改前端 Web UI
- ❌ 不做自動化測試框架
- ❌ 不將 chinese-pipeline 設為所有文件的預設模式
- ❌ 不建立泛用 Ollama 適配器
- ❌ 不增加新的 npm/frontend 依賴

---

## Verification Strategy (MANDATORY)

### Test Decision
- **Infrastructure exists**: NO（ocr-mcp 有 pytest.ini 但用戶選擇手動驗證）
- **User wants tests**: Manual-only
- **Framework**: N/A
- **QA approach**: 手動驗證 — 用實際中文合約 PDF 測試每個步驟

### Manual Verification Protocol

每個 TODO 的驗收包含：
1. **指令驗證**: 在終端機執行指定命令，確認輸出
2. **功能驗證**: 用實際中文圖片/PDF 測試 OCR 結果
3. **回歸確認**: 確保現有 backend 不受影響

---

## Task Flow

```
Task 0 (環境驗證)
    │
    ▼
Task 1 (Clone + 安裝 ocr-mcp)
    │
    ▼
Task 2 (安裝 GLM-OCR SDK + 缺失的 Ollama 模型)
    │
    ├─────────────────────────┐
    ▼                         ▼
Task 3 (修正 PP-OCRv5 中文)   Task 4 (新增 GLM-OCR backend)
    │                         │
    ├─────────────────────────┘
    ▼
Task 5 (註冊 GLM-OCR 到 BackendManager + Optimizer)
    │
    ▼
Task 6 (新增 Config 設定)
    │
    ▼
Task 7 (建立 chinese-pipeline 三引擎協作方法)
    │
    ▼
Task 8 (端到端驗證：中文合約 PDF 全流程)
```

## Parallelization

| Group | Tasks | Reason |
|-------|-------|--------|
| A | 3, 4 | 修 PP-OCR 與建 GLM-OCR backend 互不相依 |

| Task | Depends On | Reason |
|------|------------|--------|
| 1 | 0 | 確認環境正常才 clone |
| 2 | 1 | 需要 ocr-mcp 目錄結構 |
| 3 | 2 | 需要 PaddleOCR 已安裝 |
| 4 | 2 | 需要 GLM-OCR SDK 已安裝 |
| 5 | 3, 4 | 兩個 backend 都就緒才註冊 |
| 6 | 5 | Config 需配合註冊邏輯 |
| 7 | 6 | 需所有 backend + config 就緒 |
| 8 | 7 | 全流程整合測試 |

---

## TODOs

- [ ] 0. 環境驗證

  **What to do**:
  - 驗證 Windows 環境：Python 版本、GPU 狀態、Ollama 狀態
  - 確認 Ollama 上已安裝哪些模型
  - 確認 GPU VRAM 大小

  **Must NOT do**:
  - 不安裝任何東西，僅驗證

  **Parallelizable**: NO (首要任務)

  **References**:

  **Pattern References**:
  - ocr-mcp `backend_check.txt` — 範例環境檢查輸出格式

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] Using interactive_bash (tmux session):
    - Command: `python --version`
    - Expected output contains: `Python 3.10` 或更高
  - [ ] Command: `nvidia-smi`
    - Expected: 顯示 GPU 型號與可用 VRAM
  - [ ] Command: `curl -s http://localhost:11434/api/tags`
    - Expected: 回傳 JSON，列出已安裝的 Ollama 模型
  - [ ] 確認哪個 Ollama 模型已安裝（glm-ocr / deepseek-ocr），記錄缺失的

  **Commit**: NO

---

- [ ] 1. Clone 並安裝 ocr-mcp

  **What to do**:
  - Clone `https://github.com/sandraschi/ocr-mcp.git`
  - 安裝 Python 依賴（pip install -r requirements.txt 或 pip install -e .）
  - 驗證 ocr-mcp server 可啟動

  **Must NOT do**:
  - 不修改任何原始碼
  - 不安裝可選的雲端 API 依賴（Mistral 等）

  **Parallelizable**: NO (depends on 0)

  **References**:

  **Pattern References**:
  - `https://github.com/sandraschi/ocr-mcp` — 專案 README 安裝指引
  - `pyproject.toml` — 查看依賴清單
  - `requirements.txt` — pip 安裝依賴

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] Command: `git clone https://github.com/sandraschi/ocr-mcp.git`
    - Expected: 成功 clone
  - [ ] Command: `pip install -e .` (在 ocr-mcp 目錄內)
    - Expected: 無錯誤安裝完成
  - [ ] Command: `python -c "from ocr_mcp.core.backend_manager import BackendManager; print('OK')"`
    - Expected output: `OK`

  **Commit**: NO

---

- [ ] 2. 安裝 GLM-OCR SDK 與缺失的 Ollama 模型

  **What to do**:
  - `pip install glm-ocr` 安裝官方 SDK
  - 驗證 SDK 可 import：`from glm_ocr import GLMOCR`
  - 如果 Ollama 上 `glm-ocr` 未安裝：`ollama pull glm-ocr`
  - 如果 Ollama 上 DeepSeek OCR 未安裝：記錄但不必裝（ocr-mcp 走 HuggingFace）

  **Must NOT do**:
  - 不修改 ocr-mcp 原始碼
  - 不安裝不相關的模型

  **Parallelizable**: NO (depends on 1)

  **References**:

  **External References**:
  - `https://github.com/zai-org/GLM-OCR` — 官方 SDK repo，含安裝與使用範例
  - `https://huggingface.co/zai-org/GLM-OCR` — 模型卡片，含 task prompts 說明
  - `https://ollama.com/library/glm-ocr` — Ollama 上的 GLM-OCR 頁面

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] Command: `pip install glm-ocr`
    - Expected: 安裝成功，無衝突
  - [ ] Command: `python -c "from glm_ocr import GLMOCR; print('GLM-OCR SDK OK')"`
    - Expected output: `GLM-OCR SDK OK`
  - [ ] Command: `ollama list`
    - Expected: 列出模型清單，確認 `glm-ocr` 存在
  - [ ] 用簡單中文圖片測試 SDK：
    ```python
    from glm_ocr import GLMOCR
    ocr = GLMOCR()
    result = ocr("test_chinese_image.png")
    print(result)
    ```
    - Expected: 回傳含中文文字的結構化結果

  **Commit**: NO

---

- [ ] 3. 修正 PP-OCRv5 語言可配置

  **What to do**:
  - 編輯 `src/ocr_mcp/backends/ppocr_backend.py`
  - 將 `self.lang = "en"` 改為從 config 讀取，預設 `"ch"`
  - 確保 PaddleOCR 自動下載中文模型（`ch_PP-OCRv5_server_rec`）
  - 用中文圖片驗證 PP-OCRv5 輸出正確中文字

  **Must NOT do**:
  - 不改變其他邏輯
  - 不改動 API 介面
  - 不移除英文支援

  **Parallelizable**: YES (with 4)

  **References**:

  **Pattern References**:
  - `src/ocr_mcp/backends/ppocr_backend.py` — 找到 `self.lang = "en"` 那一行，修改為 `self.lang = config.ppocr_lang or "ch"`
  - `src/ocr_mcp/core/config.py` — 需新增 `ppocr_lang: str = "ch"` 欄位

  **API/Type References**:
  - PaddleOCR 官方文件：`PaddleOCR(lang='ch')` 初始化參數
  - PP-OCRv5 server det 模型支援語言：簡中、繁中、英文、日文

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] 搜尋 `self.lang = "en"` 確認修改位置
  - [ ] 修改後執行：
    ```python
    from ocr_mcp.backends.ppocr_backend import PPOCRBackend
    from ocr_mcp.core.config import OCRConfig
    config = OCRConfig()
    backend = PPOCRBackend(config)
    print(f"Language: {backend.lang}")  # Expected: "ch"
    ```
  - [ ] 用中文圖片測試：
    - Expected: 輸出含可辨識的中文字元（非亂碼/空白）

  **Commit**: YES
  - Message: `fix(ppocr): make language configurable, default to Chinese`
  - Files: `src/ocr_mcp/backends/ppocr_backend.py`, `src/ocr_mcp/core/config.py`

---

- [ ] 4. 建立 GLM-OCR Backend

  **What to do**:
  - 建立新檔案 `src/ocr_mcp/backends/glm_ocr_backend.py`
  - 實作 `GLMOCRBackend(OCRBackend)` class，包含：
    - `is_available()`: 檢查 glm-ocr SDK 是否可 import
    - `load_model()`: 初始化 `GLMOCR()` 實例
    - `process_document(image_path, ocr_mode, region)`: 呼叫 SDK 處理圖片，支援 text / format / table 模式
    - `get_capabilities()`: 回傳支援能力（中文、表格、版面分析）
  - SDK 呼叫模式：
    - 文字辨識：`ocr(image_path)` — 全文辨識
    - 表格辨識：SDK 內建表格辨識能力
  - 錯誤處理：SDK 不可用時回傳 `MockOCRBackend`

  **Must NOT do**:
  - 不使用 Ollama API（用官方 SDK）
  - 不修改其他 backend 檔案
  - 不建立泛用 Ollama 適配器

  **Parallelizable**: YES (with 3)

  **References**:

  **Pattern References**:
  - `src/ocr_mcp/backends/deepseek_backend.py` — **主要參考**: class 結構、`OCRBackend` 繼承方式、`is_available()` / `load_model()` / `process_document()` 方法簽名與回傳格式
  - `src/ocr_mcp/backends/ppocr_backend.py` — 回傳格式參考（bounding boxes + text + confidence）
  - `src/ocr_mcp/core/backend_manager.py` — 查看 `MockOCRBackend` fallback 模式的用法

  **External References**:
  - `https://github.com/zai-org/GLM-OCR` — SDK API 用法、`GLMOCR` class 的初始化與呼叫方式
  - `https://huggingface.co/zai-org/GLM-OCR` — 模型能力說明、task prompts

  **WHY Each Reference Matters**:
  - `deepseek_backend.py`: 這是最接近的參考 — 同樣是 Vision-Language 模型 backend，結構完全一致
  - `ppocr_backend.py`: 回傳格式標準（text, confidence, regions），GLM-OCR 的回傳也要符合
  - SDK GitHub: 了解 `GLMOCR()` 的 API 介面與回傳型別

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] 檔案建立：`src/ocr_mcp/backends/glm_ocr_backend.py` 存在
  - [ ] 可 import：
    ```python
    from ocr_mcp.backends.glm_ocr_backend import GLMOCRBackend
    print("Import OK")
    ```
  - [ ] `is_available()` 回傳 True：
    ```python
    from ocr_mcp.core.config import OCRConfig
    backend = GLMOCRBackend(OCRConfig())
    print(f"Available: {backend.is_available()}")  # Expected: True
    ```
  - [ ] 用中文圖片處理：
    ```python
    import asyncio
    result = asyncio.run(backend.process_document("test_chinese.png", mode="text"))
    print(result.get("text", "")[:200])
    ```
    - Expected: 回傳含中文文字的結果

  **Commit**: YES
  - Message: `feat(backend): add GLM-OCR backend via official SDK with PP-DocLayout-V3`
  - Files: `src/ocr_mcp/backends/glm_ocr_backend.py`

---

- [ ] 5. 註冊 GLM-OCR 到 BackendManager 與 Optimizer

  **What to do**:
  - 在 `src/ocr_mcp/core/backend_manager.py` 中：
    - import `GLMOCRBackend`
    - 在 backend 初始化區塊中新增 try/except 註冊（follow 現有模式）
    - 在 `backend_name_map` 加入 `"glm-ocr"` alias
    - 在 `preference_order` 加入 `"glm-ocr"`
  - 在 `src/ocr_mcp/core/backend_optimizer.py` 中：
    - 在 `get_backend_performance_profile()` 加入 `"glm-ocr"` 的效能 profile
    - 在 `model_priorities`（ModelManager）加入 `"glm-ocr": 2`
  - 用 `ast_grep_search` 搜尋所有列舉 backend 名稱的地方，確保 GLM-OCR 都有加入

  **Must NOT do**:
  - 不改變現有 backend 的註冊順序或邏輯
  - 不改變 auto-selection 對非中文文件的行為

  **Parallelizable**: NO (depends on 3, 4)

  **References**:

  **Pattern References**:
  - `src/ocr_mcp/core/backend_manager.py` — 搜尋 `self.backends["deepseek-ocr"]` 區塊，GLM-OCR 的註冊要跟在相同模式後面（try/except + MockOCRBackend fallback）
  - `src/ocr_mcp/core/backend_optimizer.py` — 搜尋 `get_backend_performance_profile` 方法，參考現有 profile 格式
  - 用 `ast_grep_search` 找到所有 `"deepseek-ocr"` 字串出現的地方 → 在同位置加入 `"glm-ocr"`

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] GLM-OCR 出現在可用 backends：
    ```python
    from ocr_mcp.core.backend_manager import BackendManager
    from ocr_mcp.core.config import OCRConfig
    bm = BackendManager(OCRConfig())
    backends = bm.get_available_backends()
    print(backends)
    assert "glm-ocr" in backends
    ```
    - Expected: `"glm-ocr"` 在清單中
  - [ ] 用 `ast_grep_search` 確認沒有遺漏的 backend 列舉位置

  **Commit**: YES
  - Message: `feat(core): register GLM-OCR backend in manager and optimizer`
  - Files: `src/ocr_mcp/core/backend_manager.py`, `src/ocr_mcp/core/backend_optimizer.py`

---

- [ ] 6. 新增 GLM-OCR 相關 Config 設定

  **What to do**:
  - 在 `src/ocr_mcp/core/config.py` 的 `OCRConfig` class 中新增：
    - `glm_ocr_enabled: bool = True` — 啟用/停用 GLM-OCR
    - `ppocr_lang: str = "ch"` — PP-OCRv5 語言設定（如果 Task 3 尚未加入）
  - 支援環境變數覆寫（follow 現有 Pydantic BaseModel 模式）

  **Must NOT do**:
  - 不增加 Ollama 相關設定（已改用 SDK）
  - 不修改現有的 config 欄位

  **Parallelizable**: NO (depends on 5)

  **References**:

  **Pattern References**:
  - `src/ocr_mcp/core/config.py` — 查看現有 `OCRConfig` class 的 Pydantic BaseModel 結構，特別是 `mistral_api_key` 等欄位的環境變數覆寫方式

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] Config 可正確讀取：
    ```python
    from ocr_mcp.core.config import OCRConfig
    config = OCRConfig()
    print(f"glm_ocr_enabled: {config.glm_ocr_enabled}")  # Expected: True
    print(f"ppocr_lang: {config.ppocr_lang}")              # Expected: "ch"
    ```
  - [ ] 環境變數覆寫：
    ```bash
    set GLM_OCR_ENABLED=false
    python -c "from ocr_mcp.core.config import OCRConfig; print(OCRConfig().glm_ocr_enabled)"
    ```
    - Expected: `False`

  **Commit**: YES (groups with 5)
  - Message: `feat(config): add GLM-OCR and PP-OCR language settings`
  - Files: `src/ocr_mcp/core/config.py`

---

- [ ] 7. 建立 chinese-pipeline 三引擎協作方法

  **What to do**:
  - 在 `src/ocr_mcp/core/backend_manager.py` 新增方法 `async def chinese_pipeline(self, image_path, ...)`
  - 三引擎各司其職邏輯：
    1. **PP-OCRv5**（第一步）：逐字辨識，取得高準確率的原始文字 + bounding boxes + confidence
    2. **GLM-OCR**（第二步）：版面分析 + 結構化，輸出 Markdown/JSON 格式的文件結構
    3. **DeepSeek-OCR**（第三步，選用）：對低信心度區域做語義補強
  - 序列化處理：一次只載入一個大模型到 GPU，避免 VRAM 衝突
  - 合併結果：回傳包含三引擎輸出的統一結果物件
  - 在 `select_backend()` 中加入 `"chinese-pipeline"` 作為 opt-in 選項
  - 錯誤處理：任一引擎失敗時跳過該引擎，用已完成的結果繼續

  **Must NOT do**:
  - 不建立泛用 pipeline 框架
  - 不將 pipeline 設為預設
  - 不同時載入多個大模型
  - 不在 pipeline 中做欄位抽取

  **Parallelizable**: NO (depends on 6)

  **References**:

  **Pattern References**:
  - `src/ocr_mcp/core/backend_manager.py` — `process_with_backend()` 方法是呼叫單引擎的參考模式
  - `src/ocr_mcp/core/backend_manager.py` — `select_backend()` 是自動選擇邏輯的入口，需在此加入 `"chinese-pipeline"` 分支

  **Documentation References**:
  - Hybrid OCR-LLM 設計模式文章：https://medium.com/ai-exploration-journey/hybrid-ocr-llm-not-a-bigger-model-but-a-smarter-pipeline-b7fed03b83fd

  **WHY Each Reference Matters**:
  - `process_with_backend()`: 理解單引擎呼叫的回傳格式，確保 pipeline 的合併結果相容
  - Hybrid OCR-LLM 文章: 架構參考 — 傳統 OCR 先抽文字，LLM 後做結構化的思路

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] Pipeline 方法存在且可呼叫：
    ```python
    from ocr_mcp.core.backend_manager import BackendManager
    from ocr_mcp.core.config import OCRConfig
    bm = BackendManager(OCRConfig())
    assert hasattr(bm, 'chinese_pipeline')
    ```
  - [ ] 用中文圖片測試 pipeline：
    ```python
    import asyncio
    result = asyncio.run(bm.chinese_pipeline("test_chinese.png"))
    print(result.keys())
    # Expected: 包含 ppocr_result, glm_result, (optional) deepseek_result
    ```
  - [ ] Pipeline 選擇可用：
    ```python
    result = asyncio.run(bm.process_with_backend("chinese-pipeline", "test_chinese.png"))
    ```
    - Expected: 回傳三引擎合併結果
  - [ ] 單引擎失敗時不中斷：
    - 暫時停用一個 backend，pipeline 仍回傳其他引擎的結果

  **Commit**: YES
  - Message: `feat(pipeline): add chinese-pipeline three-engine collaboration mode`
  - Files: `src/ocr_mcp/core/backend_manager.py`

---

- [ ] 8. 端到端驗證：中文合約 PDF 全流程

  **What to do**:
  - 準備一份掃描版中文合約 PDF（用戶提供或網路找範例）
  - 完整跑一次流程：PDF → 圖片 → chinese-pipeline → 結構化輸出
  - 驗證：
    1. PDF 轉圖片成功（每頁一張）
    2. PP-OCRv5 輸出可讀中文字
    3. GLM-OCR 輸出含版面結構的 Markdown
    4. 合併結果包含完整的文件內容
  - 記錄處理時間與 GPU VRAM 使用狀況
  - 如有明顯問題（亂碼、漏字、版面錯誤），記錄為已知限制

  **Must NOT do**:
  - 不做效能最佳化
  - 不寫自動化測試
  - 不做欄位抽取驗證

  **Parallelizable**: NO (最終驗證)

  **References**:

  **Pattern References**:
  - `src/ocr_mcp/` — `image_management(operation="convert_pdf_to_images")` 是 PDF 轉圖片的入口
  - `src/ocr_mcp/` — `document_processing(operation="process_document")` 是文件處理的入口

  **Acceptance Criteria**:

  **Manual Execution Verification:**
  - [ ] PDF 轉圖片：
    - Command: 呼叫 `convert_pdf_to_images(pdf_path, output_dir, dpi=300)`
    - Expected: 每頁產生一張 PNG
  - [ ] Chinese pipeline 處理：
    - Command: 對每頁圖片呼叫 `chinese_pipeline(image_path)`
    - Expected: 每頁回傳包含 ppocr_result + glm_result 的結果
  - [ ] 結果品質檢查：
    - PP-OCRv5 文字：可讀、無亂碼
    - GLM-OCR 結構：有段落/標題/表格分隔
  - [ ] GPU 狀況：
    - Command: `nvidia-smi`
    - Expected: VRAM 使用未超過 GPU 容量
  - [ ] 處理時間記錄：每頁 < 60 秒

  **Commit**: NO

---

## Commit Strategy

| After Task | Message | Files | Verification |
|------------|---------|-------|--------------|
| 3 | `fix(ppocr): make language configurable, default to Chinese` | ppocr_backend.py, config.py | 中文圖片 OCR 輸出正確 |
| 4 | `feat(backend): add GLM-OCR backend via official SDK with PP-DocLayout-V3` | glm_ocr_backend.py | GLM-OCR 可獨立處理中文圖片 |
| 5+6 | `feat(core): register GLM-OCR and add config settings` | backend_manager.py, backend_optimizer.py, config.py | `get_available_backends()` 含 glm-ocr |
| 7 | `feat(pipeline): add chinese-pipeline three-engine collaboration mode` | backend_manager.py | Pipeline 可依序呼叫三引擎 |

---

## Success Criteria

### Verification Commands
```bash
# 1. 所有 backend 可用
python -c "from ocr_mcp.core.backend_manager import BackendManager; from ocr_mcp.core.config import OCRConfig; bm=BackendManager(OCRConfig()); print(bm.get_available_backends())"
# Expected: 清單中含 'glm-ocr', 'pp-ocrv5', 'deepseek-ocr'

# 2. PP-OCRv5 中文可用
python -c "from ocr_mcp.core.config import OCRConfig; print(OCRConfig().ppocr_lang)"
# Expected: "ch"

# 3. Pipeline 可呼叫
python -c "from ocr_mcp.core.backend_manager import BackendManager; bm=BackendManager(__import__('ocr_mcp.core.config', fromlist=['OCRConfig']).OCRConfig()); print(hasattr(bm, 'chinese_pipeline'))"
# Expected: True
```

### Final Checklist
- [ ] GLM-OCR backend 已實作並註冊
- [ ] PP-OCRv5 可辨識中文
- [ ] chinese-pipeline 模式可用
- [ ] 至少一份中文合約 PDF 跑通全流程
- [ ] 現有 backend（DeepSeek, Florence-2 等）功能不受影響
- [ ] GPU VRAM 使用在可控範圍
- [ ] 所有「Must NOT Have」guardrails 未被違反
