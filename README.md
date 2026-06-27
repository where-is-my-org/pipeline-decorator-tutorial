# Pipeline Decorator 操作手冊（初次建置指南）

> 本手冊參考 [I Am in Your Pipeline, Decorating It With Compliance（DevJev.nl）](https://www.devjev.nl/posts/2024/i-am-in-your-pipeline-decorating-it-with-compliance/)，並依照本專案的實際檔案內容整理，提供初次建置者一步步操作的完整流程。

---

## 一、什麼是 Pipeline Decorator？

在大多數組織中，都有必須遵循的合規與安全政策。例如：所有 Pipeline 在執行實際工作之前，都必須先執行靜態程式碼分析工具。

**Pipeline Decorator（管線裝飾器）** 可以讓 `Azure DevOps Organization` 的擁有者建立一個裝飾器，在所有 Pipeline 執行階段「自動注入」指定的步驟。如此一來：

- Pipeline 的撰寫者**不需要**自行記得加入這些步驟
- 可在**整個組織層級**確保所有 Pipeline 符合公司政策

### Decorator 的兩種類型

| 類型 | 適用範圍 |
| --- | --- |
| **Build Decorator** | 適用於傳統 Build Pipeline 與較新的 YAML 多階段 Pipeline |
| **Release Decorator** | 僅適用於即將被淘汰的傳統 Release Pipeline |

> 本手冊先聚焦於 **Build Decorator**

### 注入位置（Injection Targets）

Decorator 可以注入到每個 Pipeline Job 的不同位置，由設定中的 `target` 屬性決定：

| Target | 說明 |
| --- | --- |
| `ms.azure-pipelines-agent-job.pre-job-tasks` | 在其他任務**之前**執行 |
| `ms.azure-pipelines-agent-job.post-checkout-tasks` | 在最後一個 checkout 任務**之後**執行 |
| `ms.azure-pipelines-agent-job.post-job-tasks` | 在其他任務**之後**執行 |
| `ms.azure-pipelines-agent-job.pre-task-tasks` | 在指定任務**之前**執行 |
| `ms.azure-pipelines-agent-job.post-task-tasks` | 在指定任務**之後**執行 |

---

## 二、事前準備（Prerequisites）

在開始之前，請先確認以下項目皆已備妥：

1. **權限**：確認你使用的身分是 `Azure DevOps Organization` 中 **Project Collection Administrators** 群組的成員
2. **Node.js**：在你的機器上安裝 [Node.js](https://nodejs.org/)。
3. **打包工具 TFX**：可執行下列指令安裝 TFX CLI：

   ```bash
   npm install -g tfx-cli
   ```

---

## 三、建立 Decorator 擴充功能

### 步驟 1：初始化 npm 套件

- 在事前準備建立的資料夾中執行以下指令，產生 `package.json` (此 `package.json` 用來描述擴充功能所需的相依套件)

    ```bash
    npm init -y
    ```

### 步驟 2：安裝 VSS Web Extension SDK
- 在同一個資料夾中執行以下指令，安裝 `vss-web-extension-sdk`：

    ```bash
    npm install vss-web-extension-sdk --save
    ```
    - `vss-web-extension-sdk` 會被安裝到 `node_modules` 子目錄中，提供與擴充功能所嵌入頁面溝通所需的 JavaScript API

- 安裝完成後，`package.json` 的相依套件區段應類似如下：
    ```json
    {
    "name": "pipeline-decorator",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
    },
    "keywords": [],
    "author": "",
    "license": "ISC",
    "dependencies": {
        "vss-web-extension-sdk": "^5.141.0"
    }
    }
    ```

### 步驟 3：建立 `vss-extension.json`

- 在同一個資料夾中建立 `vss-extension.json` 檔案，此檔案是擴充功能的資訊清單(manifest)，可將以下作為範本：
    ```json
    {
    "manifestVersion": 1,
    "id": "UNIQUE_ID_OF_OUR_EXTENSION",
    "publisher": "OUR_PUBLISHER_ID",
    "version": "1.0.0",
    "name": "NAME_OF_OUR_EXTENSION",
    "description": "DESCRIPTION_OF_OUR_EXTENSION",
    "public": false,
    "categories": [
        "Azure Pipelines"
    ],
    "targets": [
        {
        "id": "Microsoft.VisualStudio.Services"
        }
    ],
    "contributions": [
        {
        "id": "UNIQUE_ID_OF_OUR_CONTRIBUTION",
        "type": "ms.azure-pipelines.pipeline-decorator",
        "targets": [
            "ms.azure-pipelines-agent-job.post-checkout-tasks"
        ],
        "properties": {
            "template": "OUR_YAML_TEMPLATE_FILE_NAME.yml"
        }
        }
    ],
    "files": [
        {
        "path": "OUR_YAML_TEMPLATE_FILE_NAME.yml",
        "addressable": true,
        "contentType": "text/plain"
        }
    ]
    }
    ```

### 步驟 4：了解各欄位的意義

| 欄位 | 說明 |
| --- | --- |
| `id` | 擴充功能的唯一識別碼，通常由小寫字母、數字與連字號組成。例如：`where-is-my-pipeline-decorator` |
| `publisher` | 在 Visual Studio Marketplace 發行入口建立的 Publisher ID（步驟稍後建立，現在可先填入暫定值） |
| `version` | 擴充功能版本號，每次重新發布時都需要遞增 |
| `name` | 擴充功能名稱。例如：`Where Is My Pipeline Decorator` |
| `description` | 擴充功能簡短描述 |
| `public` | **必須設為 `false`**，否則含 Decorator 的擴充功能將無法運作 |
| `contributions[].id` | contribution 的唯一識別碼，必須在此擴充功能範圍內唯一 |
| `contributions[].targets` | Decorator 的注入位置（本專案使用 `post-checkout-tasks`） |
| `properties.template` | 包含 Decorator 內容的 YAML 檔名（需與步驟 5 建立的檔名一致） |
| `files[].path` | 一併打包的 YAML 檔案路徑 |

> ⚠️ **注意**：含 Decorator 的擴充功能，`public` 屬性**務必設為 `false`**，否則擴充功能將無法正常運作。

### 步驟 5：建立 Decorator 的 YAML 範本

- 在同一個資料夾中建立 `run-microsoft-security-devops.yml`（檔名須與 `vss-extension.json` 中 `properties.template` 的值一致，此檔案為**被注入到所有 Pipeline 中的實際內容**

- 本專案的實際範例如下（注入兩個示範任務）：

    ```yaml
    steps:
    - task: CmdLine@2
        displayName: 'Injected - Check Branch Is Master'
        env:
        SOURCE_BRANCH: $(Build.SourceBranch)
        inputs:
        script: |
            if [ "$SOURCE_BRANCH" = "refs/heads/master" ]; then
            echo "Branch is master"
            else
            echo "Branch is not master: $SOURCE_BRANCH"
            fi
    - ${{ if ne(variables['user_input'], '') }}:
        - task: CmdLine@2
        displayName: 'Injected - Print Pipeline Variable'
        env:
            USER_INPUT: $[ coalesce(variables['user_input'], '') ]
        inputs:
            script: |
            if [ -z "$USER_INPUT" ]; then
                echo "No user_input"
            else
                echo "user_input = $USER_INPUT"
            fi
    ```
- 範本內容解析
    - **第一個任務**（`Check Branch Is Master`）：讀取 `Build.SourceBranch` 變數，判斷觸發的分支是否為 `master`。
    - **第二個任務**（`Print Pipeline Variable`）：使用 `${{ if ne(...) }}` 的條件判斷式，只有當 Pipeline 變數 `user_input` 不為空時才注入並執行。

#### 💡 **條件式注入（避免重複注入）**
- 如果要注入的是如 Microsoft Security DevOps 任務，常見做法則會在 YAML 中加入條件判斷，檢查 Pipeline 是否**已經**宣告該任務，只有在缺少時才注入，避免重複。判斷所需的**任務 ID**可在該任務原始碼的 `task.json` 檔案中找到
- 如 Microsoft Security DevOps 任務的條件式注入寫法：
    ```yaml
    steps:
        - ${{ if not(containsValue(job.steps.*.task.id, '8d616517-6390-454f-b369-6fd038d8fe96')) }}:
        - task: MicrosoftSecurityDevOps@1
            displayName: 'Injected - Run Microsoft Security DevOps'
            inputs:
            command: 'run'
            policy: 'microsoft'
            break: true
    ```
---

## 四、打包並發布 Decorator 擴充功能

由於部署 Pipeline Decorator 的唯一方式，是將其打包成擴充功能並發布到 Visual Studio Marketplace，因此需要一個 Publisher 帳號

### 步驟 1：建立 Publisher 並填入 Publisher ID

- 使用 Microsoft 身分登入 [Visual Studio Marketplace 發行入口](https://marketplace.visualstudio.com/manage/createpublisher?managePageRedirect=true)
- 至少需提供 **Name** 與 **ID** (實驗環境足夠，正式環境建議完整填寫含 Logo 等所有欄位)，**ID 須在整個 Marketplace 中是唯一的**，完成後記下 ID
![alt text](image/publisher.png)
- 開啟 `vss-extension.json`，將 `publisher` 欄位替換成上一步取得的 Publisher ID

### 步驟 2：打包擴充功能
- 在專案資料夾中執行以下指令進行打包：

    ```bash
    npx tfx-cli extension create
    ```
- 若沒有錯誤，會在資料夾中產生一個 `.vsix` 檔案，輸出類似如下：
    ```text
    === Completed operation: create extension ===
    VSIX: /path/to/Where.where-is-my-pipeline-decorator-1.2.0.vsix
    Extension ID: where-is-my-pipeline-decorator
    Extension Version: 1.2.0
    Publisher: Where
    ```
    - 此 `.vsix` 檔案即為需要上傳至 Visual Studio Marketplace 的檔案。
    - 📌 **版本管理提醒**：每次修改後重新打包前，請記得在 `vss-extension.json` 中遞增 `version`（例如 `1.0.0` → `1.1.0` → `1.2.0`），否則 Marketplace 會視為相同版本

### 步驟 3：上傳擴充功能
- 前往 Visual Studio Marketplace 的[管理頁面](https://marketplace.visualstudio.com/manage)
- 在上方水平列選擇 **New extension** > **Azure DevOps**
    <img src="image/new-ado-extension.png" alt="alt text" width="400" />
- 拖放或選取你在打包步驟產生的 `.vsix` 檔案，然後點選 **Upload**
    ![alt text](image/upload-vss.png)
- 系統會開始驗證程序，若一切正確會出現綠色勾號與儲存選項
    - ℹ️ **病毒掃描**：Microsoft 會對每個新上傳或更新的擴充功能套件進行病毒掃描，在掃描完成前無法公開發布，此時擴充功能尚未對任何帳戶可見，需先分享才能安裝

### 步驟 4：分享給組織
- 選取剛剛上傳的擴充功能
- 點選名稱後方的 **…**，選擇 **Share/Unshare**
- 點選 **+ Organization**，填入你的 `Azure DevOps Organization` 名稱
    - 📌 **注意**：擴充功能只會分享給你指定的組織，僅能安裝到該根組織，若要分享給其他組織，重複此步驟即可

### 步驟 5：安裝擴充功能
- 再次點選名稱後方的 **…**，這次選擇 **View Extension**
- 點選 **Get it free** 按鈕，將擴充功能安裝到你的 `Azure DevOps Organization`

### 步驟 6：驗證安裝結果
- 前往 **Organization Settings** > **Extensions**，確認擴充功能已成功安裝。

---

## 五、測試 Decorator
- 建立一個簡單的 Pipeline
- 在 Pipeline YAML 中加入一個自訂變數 `user_input`，並給定一個值
    <img src="image/user_input.png" alt="alt text" width="400" />
- 執行該 Pipeline
- 在 Pipeline 執行畫面左側的任務清單中，應可看到被注入的任務
    ![alt text](image/check-inject-exist.png)

---

## 六、參考資料

- [Author a pipeline decorator](https://learn.microsoft.com/en-us/azure/devops/extend/develop/add-pipeline-decorator?view=azure-devops)
- [Package and publish extensions](https://learn.microsoft.com/en-us/azure/devops/extend/publish/overview?view=azure-devops)
- [Develop a web extension](https://learn.microsoft.com/en-us/azure/devops/extend/get-started/node?view=azure-devops)
- [Extension manifest reference](https://learn.microsoft.com/en-us/azure/devops/extend/develop/manifest?view=azure-devops)
- [Microsoft Security DevOps extension](https://learn.microsoft.com/en-us/azure/defender-for-cloud/azure-devops-extension)
- [原文：I Am in Your Pipeline, Decorating It With Compliance（DevJev.nl）](https://www.devjev.nl/posts/2024/i-am-in-your-pipeline-decorating-it-with-compliance/)
