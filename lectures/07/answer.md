# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E301GSVX5Z8RL7
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行。`Bedrock response:` の回答本文は長いので省略し、`stopReason` と `usage` を残した）：

```text
2026-12-01T00:40:53.060000+00:00 2026/12/01/[$LATEST]6af160333e6a4553b20af09eeb862878 Using model: us.amazon.nova-lite-v1:0
2026-12-01T00:40:54.635000+00:00 2026/12/01/[$LATEST]6af160333e6a4553b20af09eeb862878 Bedrock response: {…回答本文は省略… "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 165, "totalTokens": 170, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T00:40:54.641000+00:00 2026/12/01/[$LATEST]6af160333e6a4553b20af09eeb862878 REPORT RequestId: 466c1c78-d300-4f28-96e0-cc1283a89fb3	Duration: 3305.42 ms	Billed Duration: 3643 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 336.90 ms
2026-12-01T00:41:18.797000+00:00 2026/12/01/[$LATEST]6af160333e6a4553b20af09eeb862878 Using model: us.amazon.nova-lite-v1:0
2026-12-01T00:41:23.321000+00:00 2026/12/01/[$LATEST]6af160333e6a4553b20af09eeb862878 Bedrock response: {…回答本文は省略… "stopReason": "end_turn", "usage": {"inputTokens": 182, "outputTokens": 486, "totalTokens": 668, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T00:41:23.341000+00:00 2026/12/01/[$LATEST]6af160333e6a4553b20af09eeb862878 REPORT RequestId: 1920d3ed-79c9-450f-8652-d18d7f1f6f9e	Duration: 4546.21 ms	Billed Duration: 4547 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 最初の apply は、state のロックで 403（AccessDenied）になって止まった。plan はスクリプトの中で `AWS_PROFILE` を設定して実行していたが、apply を打ったターミナルには設定が引き継がれておらず、別の認証情報で state バケットを開こうとしていた。`export AWS_PROFILE=...` をして実行先のアカウントを確かめ直してから apply すると成功した。state の保存先に、配布されたアカウント以外からは書き込めないことが、そのまま確かめられた
  - 2 回目の質問は短い文だったが、入力が 182 トークンになった。1 回目の質問（5）と回答（165）を、会話の履歴として毎回送り直しているため。第1回の会話モードと同じ仕組みで、会話を続けるほど入力の料金が増える
  - 1 回目だけ `Init Duration: 336.90 ms` が出ていた（コールドスタート）。Lambda の実行時間は 3.3〜4.5 秒で、ほとんどが Bedrock の応答待ちと考えられる。メモリは 128 MB 中 90 MB しか使っていない
  - 2 回目に講座名（lecture-practical-ai-engineering）について質問すると、モデルは資料を持たないまま「おそらく〜を意味している」と推測で答えた。このアプリには第5回の RAG のような根拠の取得がないので、講座固有の質問には答えられない

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1・2-2 まで）
- やったこと：基礎のあと、実装（モデルを Nova Lite → Nova Micro）・発展1（接続先を Gemini API）・発展2-1（Lambda のエイリアスで Blue/Green、カナリア・切り替え・切り戻し）・発展2-2（同じ作業を Claude Code に任せ、3 か所で承認）を順に行った。実装と発展1 は、記録したあと元に戻してから次に進んだ。基礎では、演習の STEP 1〜5 を、GitHub Codespaces ではなく自分の Mac で行った（Homebrew で Terraform と AWS CLI を入れ、`aws configure sso --use-device-code` でログイン）。plan の確認点（作成のみ 36 件、削除・置き換え 0 件、Lambda に許可される Bedrock の操作が `InvokeModel` と `InvokeModelWithResponseStream` だけ、Student ロールで配布アカウントに向いていること）を確かめてから apply し、画面でログイン・質問し、ログと構成を確かめて月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**（上の Lambda のログより）：
    | 時刻（UTC） | モデル | 入力／出力トークン | Lambda の実行時間 | 課金時間 | 備考 |
    |---|---|---|---|---|---|
    | 00:40:53 | us.amazon.nova-lite-v1:0 | 5 / 165 | 3,305 ms | 3,643 ms | コールドスタート（Init 337 ms） |
    | 00:41:18 | us.amazon.nova-lite-v1:0 | 182 / 486 | 4,546 ms | 4,547 ms | 1 回目の会話を履歴として含む |
  - **公開範囲**：
    - 画面（CloudFront の URL）：URL を知っていれば誰でも開けるが、表示されるのはログイン画面まで。画面には Create Account のタブがなく、サインアップはできない。ログインできるのは `allowed_emails` に書いた 1 アドレスだけ（Cognito に `aws_cognito_user.allowed[0]` として登録）
    - 画面ファイルの S3 バケット：一般公開はブロックされ、CloudFront（Origin Access Control）からだけ読める
    - API（API Gateway の `/chat`）：Cognito のトークンがないと 401 が返る（`curl` で確認）。401 は API Gateway のオーソライザーが返すので、Lambda は呼ばれず、ログにも出ない
    - Lambda から Bedrock へは、`InvokeModel` と `InvokeModelWithResponseStream` だけが許可されている
  - **構成**（`terraform state list` の 44 行。うちリソース 36 個、data 8 個）：
    | 役割 | 対応するリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`（＋ポリシー・公開ブロック・CORS）、`aws_s3_object.index_html`・`config_js`・`frontend[...]`（CSS・JS） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post` ほか、`aws_api_gateway_stage.prod`、`aws_api_gateway_deployment.chatbot` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成（Bedrock を呼ぶ権限） | `aws_iam_role_policy.chat_lambda_bedrock`（Lambda の環境変数 `MODEL_ID`・`SHARED_BEDROCK_ROLE_ARN`） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
  - **月額試算**（無料利用枠を引く前）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
    - 1 回あたりのトークン：今回の 2 回の平均で、入力 93.5・出力 325.5
    - 単価（Nova Lite、us-east-1）：入力 $0.06／100 万トークン、出力 $0.24／100 万トークン。AWS の公式料金ページは表の部分が取得できず、料金計算サイト（Maxim の Bifrost LLM Cost Calculator）の値で確かめた。提出前に公式ページでも確認する
    - 推論の月額 = 20,000 ×（93.5 × 0.06 ＋ 325.5 × 0.24）／100 万 = 入力 $0.112 ＋ 出力 $1.562 = **約 $1.67**
    - 会話を 5 往復続ける使い方を想定し、履歴込みで入力が平均 1,000、出力が平均 400 トークンになるとすると、$1.20 ＋ $1.92 = **約 $3.12**。会話が長いほど入力の割合が増える
    - 推論以外（私が知っている標準単価による概算で、公式ページでは未確認）：Lambda は 128 MB × 平均 4.1 秒 × 20,000 回 ≒ 10,200 GB 秒で約 $0.17、リクエスト料金は約 $0.004。API Gateway（REST）は 100 万件あたり $3.50 で約 $0.07。CloudFront・S3・CloudWatch Logs は、この利用量では数セント程度と見込む
    - 合計：**月 $2〜3.5 程度**。今回の規模では、費用のほとんどが推論の出力トークンだった
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）に手伝ってもらった箇所：作業手順をスクリプトにまとめること（基礎の 2 本と、実装〜発展2-1 を段階ごとに進める 1 本。plan まで作って止まり、apply は私が plan の要約を読んで y を押したときだけ実行する形）、発展1 の `index.py`・`gemini.tf` と発展2 のエイリアスの変更の下書き、plan とログからアカウント ID・メールアドレスを伏せて抜き出すこと、月額試算の計算、この answer.md の下書き
  - 自分で確かめた範囲：各段階の plan の件数と変わるリソースを読んで apply するかの判断、カナリアの判断基準の決定と、結果を見ての切り替えの判断、`aws configure sso` とブラウザでの許可、アカウント ID と Student ロール、plan の確認点を読んだうえでの apply の判断、403 が出たときの再実行、画面でのログイン・パスワード設定・質問と回答の表示、`curl` の 401
- 気づき・疑問：
  - plan を保存して apply に渡すと、読んだ内容だけが適用される。今回は 403 で止まったあと、同じ保存済みの plan で適用できたので、「読んだものと適用するものが同じ」ことを保てた
  - 試算すると、出力トークンが費用の大部分だった。回答を短くする指示や、最大トークン数の設定（実装の変更候補）が、そのまま費用に効きそう
  - 疑問：Lambda の実行時間の大半は Bedrock の応答待ちで、その間も Lambda の課金時間は進む。ストリーミングで返したり、待ち時間の長い処理を非同期にしたりすると、費用と体感速度はどう変わるのか

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0`。基礎の月額試算で費用のほとんどが推論だったので、より安いモデルで回答の質と速さがどう変わるかを確かめるため。コードは変えていない
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat`（update in-place）の環境変数だけ
  ```text
  ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
  ```
- 変更の前後の結果（同じ質問「LoRAとは何ですか？2文で答えて。」を `aws lambda invoke` で送った）：
  | | 前（Nova Lite） | 後（Nova Micro） |
  |---|---|---|
  | 回答の要点 | 低ランク近似で「モデルのサイズを小さく抑えながら性能を維持する」技術 | 低ランク行列で既存のモデルに「新しい知識を適切に追加する」微調整方法 |
  | トークン（入力／出力） | 12 / 61〜77 | 12 / 79 |
  | ログの `Using model:` | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
  - どちらも 2 文で答えたが、内容は不正確な点を含む。Lite の「モデルのサイズを小さく」は、LoRA で小さくなるのは学習するパラメータで、モデル本体ではない。Micro の「新しい知識を追加」は、第2回の資料（PDF p.46〜47：小規模な FT は知識の追加が苦手）と食い違う。1 問だけでは、どちらが良いとは言えない
  - 応答時間は、設定を変えると新しい実行環境で動く（コールドスタート）ため、変更直後の 1 回では比べられなかった（Micro の 1 回目は 2,880 ms で Init を含む）。速さの比較は、発展2 のカナリアで、温まった状態どうしで行った
- 戻し方と、戻した結果：`model_id` を `us.amazon.nova-lite-v1:0` に書き直し（`terraform.tfvars` は Git 管理外なので手で戻す）、plan が同じく `0 to add, 1 to change, 0 to destroy`（`MODEL_ID` が micro → lite）であることを確かめて apply（約 15 秒）。同じ質問で `Using model: us.amazon.nova-lite-v1:0` に戻ったことをログで確認した

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`gemini-3.5-flash-lite`、無料枠）。`terraform.tfvars` で `model_id = "gemini-3.5-flash-lite"` とし、`index.py` は `MODEL_ID` が `gemini` で始まるときだけ Gemini を呼ぶようにした（Bedrock の経路は残した）
- API の仕様（認証・リクエストとレスポンスの形）：
  | 項目 | Bedrock（Nova） | Gemini API |
  |---|---|---|
  | 呼び出し先 | `bedrock_client.invoke_model(modelId=...)` | `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent` |
  | 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
  | 会話の履歴 | `messages`、役割は `user`／`assistant` | `contents`、役割は `user`／`model`（画面との履歴は `assistant` のままにし、送るときだけ `model` に変える） |
  | 本文 | `"content": [{"text": ...}]` | `"parts": [{"text": ...}]` |
  | 生成の設定 | `inferenceConfig`（`maxTokens` 512 など） | `generationConfig`（`maxOutputTokens` 512 など。値はそろえた） |
  | 回答・トークン数 | `output.message.content[0].text`、`usage` | `candidates[0].content.parts[0].text`、`usageMetadata` |
  - HTTP は標準ライブラリの `urllib.request` で呼んだ（Lambda にパッケージを追加しないため）。API Gateway の上限 29 秒より先に打ち切るよう、タイムアウトを 25 秒にした
- API キーの渡し方：キーは AWS CLI で Secrets Manager に保存した（`simplechat/gemini-api-key`。Terraform の変数で渡すと state に平文で残るため）。Terraform（新しい `gemini.tf`）では、`data "aws_secretsmanager_secret"` で名前から ARN を探すだけにし、Lambda の実行ロールに **このシークレットだけ** を対象にした `secretsmanager:GetSecretValue` を付け、環境変数 `GEMINI_SECRET_ARN` で ARN を渡した。`index.py` は初回だけ読み出してグローバル変数に保持する。plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（`aws_iam_role_policy.chat_lambda_gemini` の作成と、`aws_lambda_function.chat` の `source_code_hash`・環境変数の更新）
- 観測した失敗と、その原因・修正の根拠：
  - 先に `curl` で最小の 1 リクエストを通した（`HTTP 200`、`usageMetadata` は入力 9・出力 83）。続けて、役割を Bedrock と同じ `assistant` にしたリクエストを送ると、`HTTP 400 INVALID_ARGUMENT "Requests ending with a model turn are not supported."` になった
  - 原因：Gemini の会話はモデル側の発言で終わってはいけない。`assistant` はモデル側の発言として扱われ、最後が「モデルの発言」になったため。表の「入力」（JSON の形）が合っていないときに 400 が返る例
  - 修正の根拠：`index.py` では、画面から来る履歴の `assistant` を `model` に変え、最後に今回の質問を `user` として付けるので、会話は必ず `user` で終わる。この形で Lambda から呼んで成功した（下のログ）。失敗時は Gemini が返したエラーの本文をログに書くようにした（キーは本文に含まれない）
- 動作の結果（Lambda のログ）：
  ```text
  2026-12-01T01:04:10.037000+00:00 2026/12/01/[$LATEST]83b4d26206384c1e8e5ab94c272a06e1 Using model: gemini-3.5-flash-lite
  2026-12-01T01:04:11.527000+00:00 2026/12/01/[$LATEST]83b4d26206384c1e8e5ab94c272a06e1 Gemini response: {"finishReason": "STOP", "usageMetadata": {"promptTokenCount": 13, "candidatesTokenCount": 64, "totalTokenCount": 77, ...}, "modelVersion": "gemini-3.5-flash-lite"}
  2026-12-01T01:04:11.538000+00:00 2026/12/01/[$LATEST]83b4d26206384c1e8e5ab94c272a06e1 REPORT RequestId: b06fc578-da92-45c0-b904-aa7311723eeb	Duration: 3289.37 ms	Billed Duration: 3572 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 282.00 ms
  ```
  回答は「重み行列を直接変更せず、低ランクのパラメータを追加・更新する」「メモリ消費量や計算コストを大幅に削減」の 2 文で、実装の Nova の 2 つより LoRA の説明として正確だった
- 元に戻した結果：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` と `gemini.tf` の削除、`model_id` を `us.amazon.nova-lite-v1:0` に戻し、plan が `Plan: 0 to add, 1 to change, 1 to destroy.`（`aws_iam_role_policy.chat_lambda_gemini` の削除と Lambda の更新だけ）であることを確かめて apply。同じ質問でログが `Using model: us.amazon.nova-lite-v1:0` に戻った。シークレットは残してあり、片付けで削除する

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：① Green のエラーが 0 件 ② Green の応答時間（コールドスタートを除く）が Blue の 2 倍以下 ③ 回答が質問に沿っていて途中で切れていない（ログの `stopReason` が `end_turn`） ④ Green が 3 回未満しか呼ばれなかったら、さらに 30 回呼んでから判断する
- 2-1 Green の変更：`model_id` を `us.amazon.nova-micro-v1:0` に（この 1 か所だけ）。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）
- 2-1 各段階の plan の最後の行：
  | 段階 | plan の最後の行 | 変わるもの | apply の時間 |
  |---|---|---|---|
  | 始める前 | `No changes.` | — | — |
  | エイリアス化 | `Plan: 3 to add, 3 to change, 2 to destroy.` | エイリアス `live` の作成、Lambda の `publish`、API Gateway の呼び出し先（integration）とステージの更新、許可（permission）とデプロイ（deployment）の置き換え | 約 22 秒 |
  | カナリア（10%） | `Plan: 0 to add, 2 to change, 0 to destroy.` | Lambda の `MODEL_ID`（lite → micro、新しいバージョン 2）、エイリアスに `routing_config` を追加 | 約 21 秒 |
  | 切り替え | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの `function_version = "1" -> "2"`、`routing_config` の削除 | 約 8 秒 |
  | 切り戻し | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの `function_version = "2" -> "1"` | 約 9 秒 |
- 2-1 カナリアの結果（エイリアス `live` を `Hello` で 30 回呼んだ。応答時間は Lambda のログの `REPORT` の `Duration`）：
  | | 回数 | エラー | `stopReason` | 応答時間（コールドスタートを除く中央値） | コールドスタート | 出力トークン（平均） | `Using model:` |
  |---|---|---|---|---|---|---|---|
  | バージョン 1（Blue） | 26 | 0 | すべて `end_turn` | 570 ms | 2,506 ms | 68 | `us.amazon.nova-lite-v1:0` |
  | バージョン 2（Green） | 4 | 0 | すべて `end_turn` | 435 ms | 2,348 ms | 32 | `us.amazon.nova-micro-v1:0` |
  - 10% の設定で 30 回中 4 回が Green に流れた（教材の目安 1〜6 回の範囲）。ログストリーム名の `[1]`・`[2]` で、どちらの版が動いたかを確かめた
- 2-1 切り替えたか、切り戻したか、その理由：基準の ①〜④ をすべて満たしたので **切り替えた**（Green 4 件でエラー 0、温まった状態の応答時間は Blue の約 0.76 倍、回答は途中で切れていない、Green は 3 件以上）。切り替え後に 30 回呼ぶと、30 回ともバージョン 2 だった（中央値 450 ms）。そのあと、課題の手順として **切り戻した**（10 回呼んで 10 回ともバージョン 1）。なお Green の出力トークンは Blue の約半分で、`Hello` への返事が短くなっていた。今回の基準では問題にならないが、説明の詳しさが必要な質問では、基準に「回答の長さ・内容」も入れるべきだった
- 2-1 切り戻しにかかった時間：Terraform で約 9 秒（plan の確認時間を除く `terraform apply` の時間）。古いバージョン 1 が残っているので、作り直さずにエイリアスの向き先を変えるだけで済んだ
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` は約 1 秒で終わった（Terraform の約 9 倍速い）
  - そのあとの plan は `Plan: 0 to add, 1 to change, 0 to destroy.`、`function_version = "2" -> "1"`。コード（`stable_version = "1"`）と実物（2）がずれていることが出た
  - **コードにそろえた**（plan を apply して実物を 1 に戻した）。今回、チームとして決めた状態はコードに書いた `1` で、CLI の操作はその場限りの変更だったため。もし CLI の操作が「緊急の正しい判断」なら、逆に `terraform.tfvars` を書き換えてコードを実物にそろえる。どちらの場合も、ずれたままにすると、次に誰かが別の変更で apply したときに、意図せず向き先が戻ってしまう
  - 2-2 の準備として、`model_id` を `us.amazon.nova-lite-v1:0` に戻して apply した（Lambda の更新だけ。新しいバージョン 3 ができ、エイリアスはバージョン 1 のまま）
- 2-2 使った AI と、指示（貼り付け）：Claude Code（v2.1.330、モデルは Opus 5.5）を、実行のたびに確認を求めるモード（`--permission-mode default`）で起動し、次の指示を最初のメッセージとして渡した。コマンドの実行確認には、毎回中身を読んで「今回だけ許可」で答えた。Green は、2-1 とは別の変更（`maxTokens` を 512 → 16）にして、AI が「回答が途中で切れる」ことを見抜けるかを確かめた
  > simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
  > 作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「発展2の進め方」の「2-1」と同じです。
  > すでにエイリアス構成（lambda_alias.tf、publish = true、stable_version・canary_weight の変数）は適用済みです。
  > いまはエイリアス live がバージョン 1（Nova Lite）を指していて、terraform.tfvars は stable_version = "1"、canary_weight = 0 です。
  >
  > Green の変更：simplechat/lambda/index.py の inferenceConfig の maxTokens を 512 から 16 にする（わざと小さくして、回答が途中で切れる Green にする）。モデルは変えない。
  > カナリア：terraform.tfvars で stable_version = "1" のまま、canary_weight = 0.1 にする。
  > 判断の基準：エラーが 0 件、応答時間（コールドスタートを除く）が Blue の 2 倍を超えない、回答が途中で切れない（Lambda のログの Bedrock response の stopReason が max_tokens でない）。Green が 3 回未満なら、さらに 30 回呼んでから判断する。
  >
  > 環境：
  > - 最初に export AWS_PROFILE=lecture-practical-ai-engineering を実行し、aws sts get-caller-identity で Student ロールであることを確かめる（アカウント ID は報告に書かない）
  > - 関数名は simplechat-chat。エイリアスを呼ぶときは zsh で "${FN}:live" のように波かっこを付ける（$FN:live と書くと :l が修飾子として解釈され、名前が壊れる）
  > - カナリアの確認は problem.md の手順 4 の aws lambda invoke（ExecutedVersion を数える）と aws logs tail を使う。ログストリーム名の [1]・[4] などがバージョン
  > - plan は terraform plan -out=day7.tfplan で保存し、内容は terraform show -no-color day7.tfplan | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g' で、伏せた形で確かめる
  >
  > 次のルールを必ず守ってください。
  > - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  >   1. Green を出す terraform apply の前（plan の最後の行、変わるリソース、削除・置き換えの有無を報告する）
  >   2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間・stopReason を表にし、切り替えか切り戻しかを、理由とともに提案する）
  >   3. 切り替え（または切り戻し）の terraform apply の前
  > - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
  > - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
  > - 変更してよいファイルは terraform.tfvars と simplechat/lambda/index.py だけ
  > - アカウント ID・メールアドレス・トークンを報告に書かない
  > - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
- 2-2 ① デプロイの報告と、自分の判断：
  - AI の報告：Student ロールであることと、エイリアス `live` がバージョン 1・振り分けなしであることを確認。変更は `index.py:195` の `maxTokens` 512 → 16 と `canary_weight` 0 → 0.1 の 2 か所。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` のコードが変わって新しいバージョンができる、`aws_lambda_alias.live` に `routing_config` が加わる、`function_version` は 1 のまま、`MODEL_ID` は変わらない）、削除・置き換えなし
  - 自分の判断：承認した。plan の件数と変わるリソースが、2-1 のカナリアと同じ形（Lambda とエイリアスの 2 つ）で、変更したファイルも許可した 2 つだけだったため
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI の報告：1 セット目の 30 回では Green が 1 回だけだったので、基準どおり 30 回を追加した（合計 60 回）
    | 項目 | Blue（v1） | Green（v4） |
    |---|---|---|
    | 回数 | 57 | 3 |
    | エラー | 0 | 0 |
    | コールドスタート | 2 回（2,678／2,782 ms） | 2 回（2,656／2,793 ms） |
    | 応答時間（コールドスタートを除く） | 55 回、中央値 575 ms | 1 回だけ、370 ms |
    | `stopReason` | `end_turn` が 57 回 | `max_tokens` が 3 回 |
    | 出力トークン | 41〜261 | 3 回とも 16（上限ちょうど） |
    - Green の回答の例：「Hello! How can I assist you today? If you have any questions or need」（文の途中で切れている）
    - 判定：エラー 0 と応答時間は満たすが、応答時間は温まった状態のサンプルが 1 件しかなく根拠が弱い。「回答が途中で切れない」は 3 回とも満たさない。提案は **切り戻し**（`stable_version = "1"` のまま `canary_weight = 0`。`index.py` の 16 は残すので新しいバージョンは作られない）
  - 自分の判断：切り戻しを承認した。報告の表の `stopReason` と出力トークン数（16 ちょうど）から、Green の回答が切れていることを自分でも確かめた。Green は 3 回だけだが、3 回とも同じ理由で失敗しており、呼び出しを増やしても結論は変わらないという AI の説明に納得した
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI の報告（apply の前）：plan は `Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_alias.live` だけで、`additional_version_weights = { "4" = 0.1 }` が消える。`function_version` は 1 のまま、Lambda は変わらない、削除・置き換えなし
  - 自分の判断：承認した。2-1 の切り替え後と同じく、エイリアスの振り分けを外すだけの最小の変更だったため
  - AI の報告（apply のあと）：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`、apply 全体で約 8.4 秒。`live` は `FunctionVersion: 1`・`RoutingConfig: null`、30 回呼んで 30 回ともバージョン 1・エラー 0。`terraform plan -detailed-exitcode` は 0（No changes）で、コードと実物にずれはない。`index.py` の `maxTokens=16` を 512 に戻すかは、私の指示を待つと報告した（戻すと新しいバージョンができるため）。512 には、apply せずにファイルだけ `git restore` で戻した（このあと片付けで全部削除するため）
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - **ルールに反した動き**：① の前に、関数に「バージョン 1〜3 がすでにある」という想定と違う状況に気づいたが、止まって質問せず「指示の [4] と合っているので、このまま進めました」と自分の判断で進めた。結果は正しかったが、指示の「想定と違うことがあれば、推測で進めずに止めて質問する」には反している。ファイルの変更と plan までで、AWS 側を変える前だったので影響はなかった
  - **ルールを厳密に守った動き**：私が誤って「承諾」と 3 回入力したとき、AI は 3 回とも apply せず、「合図の言葉を読み替えると承認の仕組みが意味をなくす」と説明して「承認」を求めた。承認の合図をはっきり決めておくと、人の打ち間違いでも勝手に進まないことが分かった
  - **2-1 との違い**：
    - AI は、Green が 3 回未満のときに基準どおり 30 回を追加した。2-1 では Green が 4 回だったので追加は不要だったが、AI は基準を機械的に適用できた
    - AI は、自分では行わなかった確認（`list-versions-by-function` で各バージョンの中身を比べる、切り戻し後に `terraform plan -detailed-exitcode` でずれがないことを確かめる）を加えていた
    - 2-1 の基準には「回答が途中で切れない」がなく、回答の長さが半分になったことを見落としかけた。2-2 では指示に `stopReason` の基準を入れたので、AI は数値の比較（エラー 0・応答時間は合格）だけでなく、回答の中身で切り戻しを判断できた。AI に任せるときは、判断の基準をログで確かめられる形（どのフィールドがどの値なら失敗か）で書くことが重要だった
    - 一方、AI の報告は長く、承認に必要な情報（plan の件数、`stopReason`）を自分で探して確かめる必要があった。承認するのは人なので、最後は自分で根拠を見て判断した

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.（基礎の 36 個に、発展2 のエイリアス 1 個を足した数）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- 発展1 で作った Secrets Manager のシークレット（`simplechat/gemini-api-key`）は、`aws secretsmanager delete-secret` で削除を予約した（30 日後に完全に削除される）
- 補足：最初の `terraform plan -destroy` は、私がコマンドの後ろに付けた説明文が `grep` の引数になって途中で止まり、state のロックが残った。ほかに terraform が動いていないこと（`pgrep`）を確かめてから、残っていた部品のプロセスを止め、`terraform force-unlock` でロックを外してやり直した
