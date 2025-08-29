# Atlantis 專案全面分析與使用說明

這份文件提供了對 Atlantis 專案的全面分析，旨在幫助開發者快速了解其架構、各個元件的功能以及如何使用。

## 1. 專案總覽

**Atlantis** 是一個複雜的、由多個元件組成的系統，其主要目標是**自動化地發現、分析及修補軟體中的弱點**。這是為 AIxCC 決賽所設計的網路推理系統 (Cyber Reasoning System, CRS)。

整個 repo 主要可以分為三個核心部分：

- **`example-crs-webservice/`**: 核心應用程式，包含所有用於弱點分析和處理的後端微服務。
- **`example-crs-architecture/`**: 基礎設施與部署，包含將整個系統部署到雲端 (Azure) 所需的設定檔和腳本。
- **`example-crs-appendix/`**: 附屬工具，主要包含用於訓練 AI/ML 模型所需的工具和腳本。

---

## 2. 核心服務 - `example-crs-webservice`

這是 Atlantis 系統的大腦，由一系列協同工作的微服務組成，每個服務都有特定的功能。這些服務被設計成 Docker 容器，以便於部署和管理。

**主要模組包括：**

- `crs_webserver`: 系統的主要 API 伺服器，負責接收競賽平台下達的任務。
- `crs-java`: 專門用於分析 Java 專案的弱點檢測框架。
- `crs-multilang`: 整合了大型語言模型 (LLM) 的多語言弱點檢測系統。
- `crs-patch`: 用於自動生成修補程式 (Patch) 的系統。
- `crs-sarif`: 基於 SARIF 格式的弱點分析工具，用於生成、驗證和分析報告。
- `crs-userspace`: 針對 C/C++ 的微服務，使用 Kafka 進行工作流程管理。
- `litellm`: 一個 LLM 閘道，能以 OpenAI 的標準格式呼叫各種 LLM API。

**如何建置 (How to Use):**

此目錄下的服務可以透過根目錄的 `build.py` 腳本來建置成 Docker 映像。

1.  **建置單一服務** (例如 `crs_webserver`):
    ```bash
    ./build.py build --target crs_webserver
    ```

2.  **建置並推送所有服務到 Docker Registry**:
    ```bash
    # 需要提供你的 Docker Registry 位址和版本號
    ./build-all.py build --push <your-docker-registry> <version>
    ```

---

## 3. 部署架構 - `example-crs-architecture`

這個目錄包含了將 Atlantis 部署到 **Azure Kubernetes Service (AKS)** 的所有基礎設施即程式碼 (IaC) 設定。它使用 **Terraform** 來自動化建立雲端資源，並透過 `Makefile` 簡化整個部署流程。

**主要功能：**

- 自動建立一個 AKS 叢集。
- 設定網路、儲存和節點池 (Node Pools)。
- 將 `example-crs-webservice` 中建置好的 Docker 映像部署到 Kubernetes 叢集中。

**如何部署 (How to Use):**

部署過程相對複雜，需要具備 Azure 和 Kubernetes 的基本知識。

1.  **滿足先決條件**:
    -   安裝 Azure CLI, Terraform, `kubectl`。
    -   擁有一個有效的 Azure 訂閱和相關權限。
    -   取得 Tailscale 和 GitHub 的存取憑證。

2.  **設定環境變數**:
    -   在 `example-crs-architecture/env` 檔案中填入所有必要的環境變數，例如 Azure 的金鑰、API 主機名稱、各種認證等。

3.  **執行部署**:
    -   登入 Azure (`az login`)。
    -   在 `example-crs-architecture` 目錄下執行 `make up`。這個指令會自動執行 Terraform 和 `kubectl` 指令來完成整個叢集的建立與部署。

4.  **銷毀資源**:
    -   若要刪除所有已部署的資源，可以執行 `make down`。

---

## 4. AI 模型訓練 - `example-crs-appendix`

此目錄包含支援性的工具，其中最重要的是 `pcb/` 子目錄，它提供了一套完整的 **AI 模型訓練流程**。

**主要功能：**

- 專為微調 (Fine-tuning) **Llama 3.2** 這類大型語言模型而設計。
- 訓練完成的模型可以被 `crs-multilang` 或 `crs-patch` 等服務使用，以提高弱點檢測和程式碼修補的準確性。

**如何訓練 (How to Use):**

1.  **滿足先決條件**:
    -   一台有 NVIDIA GPU 和 CUDA 環境的機器。
    -   擁有 Hugging Face、OpenAI 及 `wandb` 的認證。
    -   安裝 `uv` (Python 套件管理工具) 和 `global`。

2.  **執行訓練**:
    -   使用 `uv sync` 安裝所需的 Python 依賴。
    -   根據 `pcb/.env.example` 建立並填寫 `.env` 檔案。
    -   執行 `uv run scripts/preload.py` 預載資料。
    -   執行 `uv run scripts/train.py` 開始訓練。

---

## 總結

這個 repo 是一個功能強大但結構複雜的專業級專案。它的使用方式可以分為三個主要階段：

1.  **模型訓練 (可選)**: 在 `example-crs-appendix/` 中訓練自訂的 AI 模型。
2.  **服務建置**: 在 `example-crs-webservice/` 中將核心微服務打包成 Docker 映像。
3.  **系統部署**: 在 `example-crs-architecture/` 中將所有服務部署到雲端的 Kubernetes 叢集上運行。
