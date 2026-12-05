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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3G2N5AD5FUXKX
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T11:51:06.298000+00:00 2026/11/30/[$LATEST]42ded69aac6f4730816703355cc9ad31 Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:51:07.426000+00:00 2026/11/30/[$LATEST]42ded69aac6f4730816703355cc9ad31 Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンソースの言語モデルであるOpen Assistantです。様々な質問に答えることができるように訓練されていますが、質問に対する正確性や安全性を保証するものではありません。また、人間ではありません。質問があれば、お手伝いできることをお探しください。ただし、質問に対する回答はあくまで一般的な情報に基づくものであり、専門的なアドバイスや意見を求める場合には、専門家に相談することをお勧めします。また、安全性や倫理性に関連する質問については、慎重に検討し、適切な行動を取ることが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 131, "totalTokens": 136, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:51:07.439000+00:00 2026/11/30/[$LATEST]42ded69aac6f4730816703355cc9ad31 REPORT RequestId: 5e0e27e4-9242-4594-91b0-0ec7a7fb9d40    Duration: 3027.56 ms    Billed Duration: 3374 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 346.27 ms
```

- 気づき・疑問：
  - 気づき：Nova Lite に「あなたは誰か」を聞いたところ、「オープンソースの言語モデルである Open Assistant です」と事実と異なる自己紹介が返った。システムプロンプトでモデルの立場を与えていないと、自分の正体についてもハルシネーションが起きる。利用者向けに公開するなら、システムプロンプトで役割を明示する必要があると感じた。
  - 気づき：`REPORT` の行で、`Billed Duration`（3374 ms）が `Duration`（3027.56 ms）と `Init Duration`（346.27 ms）の合計とほぼ一致しており、コールドスタートの初期化時間も課金対象に入っていることが読み取れた。
  - 気づき：ログの時刻を見ると、`Using model` から `Bedrock response` までは約 1.1 秒なのに、ハンドラ全体は約 3 秒かかっている。差の約 1.9 秒は、初回呼び出しで行う boto3 クライアントの作成などに使われたと考えられる。メモリ 128 MB（CPU もメモリに比例して小さい）の影響があるのか、メモリを増やすと速くなって結果的に安くなるのかが疑問。`Max Memory Used` も 90 MB と、上限の 128 MB に近い。
  - 気づき：ログインせずに API を呼ぶと 401 が返り、Lambda のログには何も出なかった。認証を API Gateway（Cognito オーソライザー）で止めているので、不正なリクエストでは Lambda も Bedrock も動かず、料金もかからない作りになっている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**（STEP 5 の手順 7 のコマンドで見た Lambda のログ。時刻は UTC）
    - 2026-11-30T11:51:06〜07（演習時。「あなたは誰」と質問）：モデル `us.amazon.nova-lite-v1:0`、トークン数 入力 5 / 出力 131（合計 136）、`Duration` 3027.56 ms、`Billed Duration` 3374 ms、`Init Duration` 346.27 ms（コールドスタート）、メモリ 128 MB 中 90 MB 使用
    - 2026-12-05T00:10:25〜26（宿題時。「こんにちは」と質問）：モデル `us.amazon.nova-lite-v1:0`、トークン数 入力 3 / 出力 37（合計 40）、`Duration` 2683.14 ms、`Billed Duration` 3063 ms、`Init Duration` 379.19 ms（コールドスタート）、メモリ 128 MB 中 90 MB 使用
    - どちらも `Switching to the shared Bedrock role` の行は出ておらず、自分のアカウントの Bedrock で回答が生成されている。`Using model:` から `Bedrock response:` までは約 0.9〜1.1 秒
  - **公開範囲**
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開ける（`curl` で 200）。ただし表示されるのはログイン画面だけで、チャットはできない。S3 バケットはパブリックアクセスブロックが 4 項目とも有効で、S3 の URL を直接開くと 403。画面のファイルは CloudFront（OAC）経由でしか読めない
    - API（API Gateway の `/chat`）：認可の方式は `COGNITO_USER_POOLS`。トークンなしでも、でたらめなトークンでも 401 で、Lambda も Bedrock も動かない。ログインした利用者の ID トークンがあるときだけ回答が返る
    - サインアップ：ユーザープールが `AllowAdminCreateUserOnly = true` で、`sign-up` API を直接呼んでも `NotAuthorizedException: SignUp is not permitted for this user pool` になる。登録されている利用者は、Terraform の `allowed_emails` から作られた 1 人だけ
    - ログインしないとできないこと：チャットの画面を使うこと、API を呼んで回答をもらうこと（Bedrock の利用）。ログインせずにできるのは、ログイン画面（HTML・JS・CSS と `config.js`）を開くことだけ
  - **構成**（`terraform state list` のうち、リソース 36 個を役割ごとに分けたもの。`data.` の 8 個はリソースではないので除く）

    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/…js"]`、`aws_s3_object.frontend["assets/…css"]` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_method.options` ほか CORS 用の 8 個（`options` の method・integration・method_response・integration_response × `root`/`chat`）、`aws_api_gateway_gateway_response.cors` × 2（4XX・5XX）、`aws_lambda_permission.api_gateway`（API Gateway から Lambda を呼ぶ許可） |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼ぶ権限と、共有ロールを引き受ける権限）。Bedrock 自体は Terraform のリソースではなく、Lambda の環境変数 `MODEL_ID` でモデルを指定している |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**（us-east-1。単価は AWS Price List API（`aws pricing get-products`）で 2026-12-05 に取得。無料利用枠を引く前の金額）
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回/月**
    - 1 回あたりのトークン数：ログで見た 1 往復目は 入力 3〜5 / 出力 37〜131。ただし会話を続けると、それまでの会話も入力に入る。1 回の会話を 5 往復、1 往復を「質問 約 10 + 回答 約 130 トークン」と仮定すると、k 往復目の入力は約 10 + 140 ×（k − 1）トークンで、5 往復の平均は約 290。そこで **入力 300 / 出力 130 トークン** とした
    - 単価（Amazon Nova Lite、オンデマンド）：入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン。`us.` で始まるクロスリージョン推論でも、呼び出し元リージョンの単価がかかる
    - **推論の月額** = 20,000 ×（300 × $0.00000006 ＋ 130 × $0.00000024）= 20,000 × $0.0000492 ≒ **$0.98/月**（参考：ログで見た 1 往復目の最大値 入力 5 / 出力 131 のままなら $0.63/月）
    - そのほかのサービス（同じ前提）
      - Lambda：実行時間をログのコールドスタートの値に寄せて 3 秒/回と多めに見積もる。20,000 × 3 秒 × 0.125 GB = 7,500 GB 秒 × $0.0000166667 ≒ $0.13。リクエスト 20,000 × $0.0000002 ≒ $0.004
      - API Gateway（REST API）：20,000 × $0.0000035 = $0.07
      - CloudWatch Logs：1 回あたり約 2 KB（`Bedrock response` に回答の全文が出る）× 20,000 ≒ 0.04 GB × $0.50/GB ≒ $0.02（保存料 $0.03/GB 月は、ほぼ 0）
      - CloudFront：画面のファイルは合計約 1.1 MB（圧縮前）。100 人 × 20 日 = 2,000 回開き、キャッシュや圧縮が効かないとして 2.2 GB × $0.114/GB（日本から利用）≒ $0.25
      - S3：CloudFront からの読み込みはキャッシュに乗るので、ほぼ 0
    - **合計：約 $1.5/月**（うち推論が約 $1.0）。コストは利用量にほぼ比例するので、会話が長くなる（入力が増える）場合や、出力が長い回答が多い場合に増える。出力の単価は入力の 4 倍なので、回答の長さの影響が大きい
    - 無料利用枠：Lambda（月 100 万リクエスト・40 万 GB 秒）と CloudFront（月 1 TB）は、この利用量なら無料利用枠に収まる見込み。API Gateway の無料利用枠は、アカウントを作った時期によって条件が違うので、自分のアカウントの条件は未確認。Bedrock には無料利用枠がない
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude Code）を使った箇所：基礎の記録で、ログの取得、`terraform state list` の分類、公開範囲の確認（`curl` で画面・API・S3 を開く、Cognito の設定と `sign-up` の確認、API Gateway の認可方式の確認）、AWS Price List API での単価の取得、月額試算の計算と下書き。実装で、変更の内容（システムプロンプトの追加）を決めることとコードの変更、plan と apply、変更の前後と戻したあとの Lambda の呼び出し、ログからのトークン数の集計、元に戻す作業、記録の下書き。発展1 で、`curl` での最小のリクエストと失敗の確かめ、Secrets Manager へのキーの保存（キーの値は表示していない）、`index.py`・`lambda.tf` の変更、plan と apply、Lambda の呼び出しとログの確認、元に戻す作業、記録の下書き
  - 自分で確かめた範囲：ブラウザで公開 URL を開き、ログインして質問し、回答が返ることを確かめた
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - 変更したところ：`simplechat/lambda/index.py` の `request_payload` に、システムプロンプト（`system`）を 1 つ追加した（生成の設定の変更。変更は 5 行の追加だけ）

    ```python
    "system": [{"text": "あなたは simplechat という社内向けチャットアプリのアシスタントです。"
                        "Amazon Bedrock 上の Amazon Nova Lite モデルで動いています。"
                        "自分が何者かを聞かれたら、この事実だけを答え、ほかの製品やプロジェクトの名前を名乗らないでください。"
                        "わからないことは、わからないと答えてください。"}],
    ```

  - 理由：演習で「あなたは誰か」と聞くと、Nova Lite が「Open Assistant です」と事実と違う自己紹介をした。元のコードはシステムプロンプトを渡しておらず（ログの `inputTokens` が 3〜5 で、質問の文だけが入力になっている）、モデルに自分の立場を伝えていないことが原因だと考えた。利用者に公開するアプリで別の製品を名乗るのは誤解のもとなので、システムプロンプトでアプリとモデルの立場を与えれば直るかを確かめた
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat` だけが update in-place。変わるのは `source_code_hash`（コードの zip のハッシュ）と `last_modified` だけで、環境変数・権限・ほかのリソースは変わらない。削除（destroy）や置き換え（replace）はない

    ```text
      # aws_lambda_function.chat will be updated in-place
      ~ resource "aws_lambda_function" "chat" {
            id                             = "simplechat-chat"
          ~ last_modified                  = "2026-11-30T11:45:53.780+0000" -> (known after apply)
          ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "STL2LjO3HCqoFXjyAFhkmBbHKr6DFntQxjlapcynXmQ="
            tags                           = {}
            # (30 unchanged attributes hidden)

            # (4 unchanged blocks hidden)
        }

    Plan: 0 to add, 1 to change, 0 to destroy.
    ```

  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：
  - 方法：同じ質問「あなたは誰ですか？」（会話履歴なし）を、変更前と変更後に 3 回ずつ送った。`temperature` が 0.7 で回答が毎回変わるため、1 回ではなく 3 回で比べた。送るときは `aws lambda invoke` で Lambda を直接呼んだ（API Gateway の認証は通らないが、動くコードと Bedrock の呼び出しは画面から送ったときと同じ）
  - 変更前（3 回とも 200）：3 回とも、オープンソースの AI だと名乗り、うち 2 回は「Open Assistant」とはっきり名乗った
    - 1 回目「私はオープンソースの人工知能アシスタントです。……開発者やコミュニティの貢献により、常に学習と進化しています。」
    - 2 回目「私はオープンソースの言語モデルで、具体的には「Open Assistant」です。……」
    - 3 回目「私はオープンアシスタント（Open Assistant）です。……私はオープンソースのプロジェクトとして開発されており、……」
  - 変更後（3 回とも 200）：3 回とも、システムプロンプトのとおりに正しく名乗った
    - 1 回目「私は Simplechat という社内向けチャットアプリのアシスタントです。Amazon Bedrock 上の Amazon Nova Lite モデルで動いています。」
    - 2・3 回目「私は simplechat という社内向けチャットアプリのサポートアシスタントです。Amazon Bedrock 上の Amazon Nova Lite モデルで動いています。」
  - ログで見た違い（Lambda のログの `usage` と `REPORT`）

    | | 入力トークン | 出力トークン | 実行時間（コールドスタート以外） |
    |---|---|---|---|
    | 変更前 | 5 | 85、86、140 | 954 ms、1322 ms |
    | 変更後 | 80 | 34、36、36 | 512 ms、469 ms |

    - システムプロンプトの分だけ、入力が 1 回あたり 75 トークン増えた。基礎の月額試算（20,000 回/月）に当てはめると、20,000 × 75 × $0.00000006 ≒ $0.09/月の増加
    - 一方で、自己紹介の回答が短くなり、出力は 1 回あたり約 50〜100 トークン減った。出力の単価は入力の 4 倍なので、この質問に限れば費用も実行時間も減った
  - ほかの質問への影響：変更後に「日本の首都はどこですか？」と聞くと「日本の首都は東京です。」と普通に答えた（変更前は試していないので、この質問での比較はしていない）
- 戻し方と、戻した結果：
  - 戻し方：`git diff` で変更が `simplechat/lambda/index.py` だけであることを確かめ、`git restore simplechat/lambda/index.py` で戻した。そのあと `terraform plan -out=day7.tfplan` → `terraform apply day7.tfplan`
  - 戻すときの plan：`aws_lambda_function.chat` の `source_code_hash` が `"STL2LjO3…"` → `"brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="`（演習で作ったときの値）に戻るだけで、最後の行は `Plan: 0 to add, 1 to change, 0 to destroy.`
  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - 戻した結果：
    - Lambda の `CodeSha256`（`aws lambda get-function-configuration`）が `brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=` になり、演習で作ったときと同じコードに戻った
    - もう一度 `terraform plan` を実行すると、変更なし（`-detailed-exitcode` で 0）だった
    - 同じ質問を送ると「私はオープンアシスタント（Open Assistant）です。……」と、変更前と同じ誤った自己紹介に戻った

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先：A（外部の LLM API）の Gemini API（`generateContent`）。第1回から使っている自分の API キー（Codespaces secret の `GEMINI_API_KEY`）と無料枠を使った
  - モデル：`gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` で指定し、今までと同じ環境変数 `MODEL_ID` で Lambda に渡した）
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`（HTTPS）
  - 認証：リクエストヘッダー `x-goog-api-key: <API キー>`。Bedrock のように IAM ロールで認証するのではなく、キーを持っていれば誰でも呼べる
  - リクエスト：`{"contents": [{"role": "user", "parts": [{"text": "..."}]}, {"role": "model", ...}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}`。会話の役割は `user`・`model` で、本文は `parts`
  - レスポンス：回答は `candidates[0].content.parts[*].text`、止まった理由は `candidates[0].finishReason`（`STOP` など）、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`・`totalTokenCount`）。`parts` には `thoughtSignature`（推論の署名。長い文字列）も入って返ってきた
  - まず Codespaces から `curl` で最小の 1 リクエスト（「桃太郎の話を3行で教えて」）を送り、HTTP 200 と上の形を確かめてから `index.py` を書き換えた
  - `index.py` で変えたところ（`invoke_bedrock(...)` の呼び出しを置き換え）
    - `invoke_gemini(messages, generation_config)` を追加。Python 標準の `urllib.request` で POST する（Lambda には `index.py` だけをアップロードしているので、外部パッケージは使わない）。タイムアウトは 25 秒にした（API Gateway の上限 29 秒より短くするため）
    - 画面とやりとりする `conversationHistory` の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変える
    - 回答は `parts` のうち `text` を持ち、`thought` でないものをつなげて取り出す。空のとき（安全性のフィルタなどで止まったとき）は `finishReason` と `promptFeedback` を入れたエラーにして 500 を返す
    - HTTP のエラー（`HTTPError`）は、ステータスと本文をログに書く（キーはヘッダーにしか入らないので、本文には出ない）
    - ログは `Gemini response:` の行に応答を書く。`thoughtSignature` は長いだけなので、ログからは外した
- API キーの渡し方：
  - `aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"` で、Terraform を通さずに Secrets Manager に保存した（キーの値は画面に表示していない）
  - `lambda.tf` に 3 つを追加した
    - `data "aws_secretsmanager_secret" "gemini_api_key"`：名前からシークレットを探す。ARN などの情報だけを読み、キーの値は state に入らない
    - `aws_iam_role_policy.chat_lambda_gemini_secret`：Lambda の実行ロールに、このシークレットの ARN だけを対象にした `secretsmanager:GetSecretValue` を付ける（`resources = ["*"]` にはしない）
    - Lambda の環境変数 `GEMINI_SECRET_ARN` にシークレットの ARN を渡す
  - `index.py` では、`boto3.client("secretsmanager").get_secret_value(SecretId=...)["SecretString"]` でキーを読み、グローバル変数に入れて、同じ Lambda の 2 回目以降は読み直さない
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`。`aws_iam_role_policy.chat_lambda_gemini_secret` の作成（`Action = "secretsmanager:GetSecretValue"`、`Resource = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-NCl1uC"`）と、`aws_lambda_function.chat` の update in-place（`source_code_hash`、環境変数 `GEMINI_SECRET_ARN` の追加、`MODEL_ID` が `"us.amazon.nova-lite-v1:0" -> "gemini-3.5-flash-lite"`）だけで、キーの値は plan に出ていない
  - apply の最後の行：`Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
  - apply のあとに `terraform show -json` の中にキーの文字列が含まれるかを数え、0 件だった（state にキーが入っていない）
  - Bedrock の権限（`bedrock-invoke`）は外していない。発展2 で元に戻すので、変更を Gemini の分だけにした
- 観測した失敗と、その原因・修正の根拠：
  - `index.py` を書き換える前に、`curl` でわざと形を崩したリクエストを送り、どの間違いがどのエラーになるかを確かめた

    | 試したこと | 合わせること | 返ったもの | 原因と、コードでの対処 |
    |---|---|---|---|
    | キーのヘッダーなし | 認証 | 403 `PERMISSION_DENIED`「Permission denied on the service.」 | キーを渡していない。Secrets Manager から読んだキーを、必ず `x-goog-api-key` に付ける |
    | でたらめなキー | 認証 | 400 `INVALID_ARGUMENT`「API key not valid.」 | 認証の失敗でも 401 ではなく 400 が返る。ステータスだけでは入力の誤りと区別できないので、エラーの本文（`status`・`message`）をログに残すようにした |
    | 存在しないモデル名 | 接続（パス） | 404 `NOT_FOUND`「models/gemini-no-such-model is not found for API version v1beta …」 | モデル名は URL のパスに入る。`MODEL_ID` に Bedrock の ID が残っていると 404 になるので、`terraform.tfvars` の `model_id` も変えた |
    | Bedrock の形のまま（`messages`・`content`） | 入力 | 400 `INVALID_ARGUMENT`「Unknown name "messages": Cannot find field.」 | Gemini は `contents`・`parts`。Bedrock 用のペイロードの組み立てを、Gemini 用に書き直した |
    | 役割を `assistant` のまま送った | 入力 | 200（エラーにならず、「私の名前は？」に「太郎さんです」と履歴を踏まえて答えた） | 今は受け付けられたが、ドキュメント上の役割は `user`・`model`。将来エラーになったり履歴の扱いが変わったりしないように、送るときに `model` に変えた |

  - レスポンスの形：`curl` の結果で、`parts` に `text` と一緒に `thoughtSignature` が入っていた。`parts[0]["text"]` だけを決め打ちで読むと、`text` のない part や `thought` の part が来たときに壊れるので、`text` を持ち `thought` でない part をつなげるようにした
  - 利用の上限（429）：無料枠のレート制限に当たるほどは送っていないので、今回は観測していない。Lambda から呼んだときも同じ制限がかかるので、混み合うと 500（ログに `Gemini API returned HTTP 429`）になる
  - 書き換えたあと、Lambda からの呼び出しで失敗は出なかった（3 回とも 200）
- 動作の結果（Lambda のログなど）：
  - 3 つの質問を `aws lambda invoke` で送り、3 つとも 200 で回答が返った

    ```text
    2026-12-05T00:35:08.890000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 Using model: gemini-3.5-flash-lite
    2026-12-05T00:35:13.128000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 Gemini response: {"candidates": [{"content": {"parts": [{"text": "私はGoogleが開発したAIアシスタントです。何かお手伝いできることはありますか？"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 5, "candidatesTokenCount": 20, "totalTokenCount": 25, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 5}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "PVwTa5zIL_6jo_UPhPyn0Ao"}
    2026-12-05T00:35:13.130000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 REPORT RequestId: 3ba17b8e-57d4-4870-94d6-03d27499ca2e	Duration: 6070.32 ms	Billed Duration: 6439 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 368.13 ms
    2026-12-05T00:35:14.183000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 Using model: gemini-3.5-flash-lite
    2026-12-05T00:35:14.510000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 Gemini response: {"candidates": [{"content": {"parts": [{"text": "日本の首都は東京です。"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 7, "candidatesTokenCount": 6, "totalTokenCount": 13, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 7}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "QlwTa7TVD_GRiLMPo-zq4QM"}
    2026-12-05T00:35:14.512000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 REPORT RequestId: 15b28443-b060-4fe5-a45d-c90b1f71af28	Duration: 329.44 ms	Billed Duration: 330 ms	Memory Size: 128 MB	Max Memory Used: 93 MB
    2026-12-05T00:35:15.569000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 Using model: gemini-3.5-flash-lite
    2026-12-05T00:35:19.116000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 Gemini response: {"candidates": [{"content": {"parts": [{"text": "あなたの名前は太郎さんです。"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 17, "candidatesTokenCount": 7, "totalTokenCount": 24, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 17}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "Q1wTa-TfJ_uPytMP07OIiQs"}
    2026-12-05T00:35:19.118000+00:00 2026/12/05/[$LATEST]51afd77d3e37471d8e0f0ce1681b7a97 REPORT RequestId: 75d2beeb-1c35-40e7-b748-2bcbf1910d0d	Duration: 3549.63 ms	Billed Duration: 3550 ms	Memory Size: 128 MB	Max Memory Used: 93 MB
    ```

  - 「あなたは誰ですか？」には「Google が開発した AI アシスタント」と答えた。Nova Lite（システムプロンプトなし）のように別の製品を名乗ることはなかった
  - 3 つ目は、会話の履歴（「私の名前は太郎です」→ 画面側の役割 `assistant` の返事）を付けて「私の名前は？」と聞いた。「あなたの名前は太郎さんです。」と答え、`assistant` → `model` の変換で履歴が正しく渡っていることを確かめた
  - 時間：1 回目は 6.07 秒（`Init Duration` 368 ms のコールドスタートに、Secrets Manager の読み出しと Gemini の応答待ちが重なった）。2 回目は 0.33 秒、3 回目は 3.55 秒で、Gemini 側の応答時間のばらつきが大きい。どれも Lambda のタイムアウト（30 秒）と API Gateway の上限（29 秒）には十分余裕がある
  - Bedrock を呼ばなくなったので、`Switching to the shared Bedrock role` の行は出ず、共有の Bedrock も使っていない
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 戻し方：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`terraform.tfvars` の `model_id` を手で `"us.amazon.nova-lite-v1:0"` に書き直した。そのあと `terraform plan -out=day7.tfplan` → `terraform apply day7.tfplan`
  - plan の最後の行：`Plan: 0 to add, 1 to change, 1 to destroy.`（`aws_iam_role_policy.chat_lambda_gemini_secret` の削除と、`aws_lambda_function.chat` の `source_code_hash` が `"brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="` に戻り、環境変数 `GEMINI_SECRET_ARN` が消え、`MODEL_ID` が `"gemini-3.5-flash-lite" -> "us.amazon.nova-lite-v1:0"`。出力の `model_id` も戻る）
  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  - ログの `Using model:`：

    ```text
    2026-12-05T00:36:38.677000+00:00 2026/12/05/[$LATEST]0b1471a3def34bd39f6a8fbe7acedccb Using model: us.amazon.nova-lite-v1:0
    ```

  - そのほかに確かめたこと：「日本の首都はどこですか？」に 200 で回答が返った。Lambda の `CodeSha256` が演習で作ったときと同じ値で、環境変数は `MODEL_ID` と `SHARED_BEDROCK_ROLE_ARN` だけになった。もう一度 `terraform plan` を実行すると、変更なしだった
  - Secrets Manager のシークレット `simplechat/gemini-api-key` は残してある（1 件あたり月 $0.40）。AWS を使い終えるときの片付けで、`aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery` で削除する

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
