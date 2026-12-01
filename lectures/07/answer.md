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

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を、GitHub Codespaces ではなく自分の Mac で行った（Homebrew で Terraform と AWS CLI を入れ、`aws configure sso --use-device-code` でログイン）。plan の確認点（作成のみ 36 件、削除・置き換え 0 件、Lambda に許可される Bedrock の操作が `InvokeModel` と `InvokeModelWithResponseStream` だけ、Student ロールで配布アカウントに向いていること）を確かめてから apply し、画面でログイン・質問し、ログと構成を確かめて月額を試算した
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
  - AI（Claude）に手伝ってもらった箇所：作業手順を 2 つのスクリプト（plan まで、動作確認）にまとめること、plan とログからアカウント ID・メールアドレスを伏せて抜き出すこと、月額試算の計算、この answer.md の下書き
  - 自分で確かめた範囲：`aws configure sso` とブラウザでの許可、アカウント ID と Student ロール、plan の確認点を読んだうえでの apply の判断、403 が出たときの再実行、画面でのログイン・パスワード設定・質問と回答の表示、`curl` の 401
- 気づき・疑問：
  - plan を保存して apply に渡すと、読んだ内容だけが適用される。今回は 403 で止まったあと、同じ保存済みの plan で適用できたので、「読んだものと適用するものが同じ」ことを保てた
  - 試算すると、出力トークンが費用の大部分だった。回答を短くする指示や、最大トークン数の設定（実装の変更候補）が、そのまま費用に効きそう
  - 疑問：Lambda の実行時間の大半は Bedrock の応答待ちで、その間も Lambda の課金時間は進む。ストリーミングで返したり、待ち時間の長い処理を非同期にしたりすると、費用と体感速度はどう変わるのか

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
