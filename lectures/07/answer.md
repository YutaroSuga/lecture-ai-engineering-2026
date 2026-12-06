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

- どこまで進んだか：発展2
- やったこと：
  - 基礎：演習で作った simplechat の動作をログで確かめ、公開範囲（画面・API・サインアップ）を調べ、`terraform state list` のリソースを役割ごとに分け、月額を試算した
  - 実装：`index.py` にシステムプロンプトを追加し、plan と apply をして、変更の前後で回答とトークン数を比べた。記録後に元に戻した
  - 発展1：LLM の接続先を Bedrock から Gemini API に変えた（API キーは Secrets Manager に保存し、`index.py` から標準ライブラリで呼び出した）。失敗と修正を記録し、元に戻した
  - 発展2-1：Lambda のエイリアス `live` を作り、モデルを `nova-micro` に変えた Green に 10% を流して、基準に照らして切り替えた。その後、`stable_version` で切り戻し、かかった時間を測った。CLI でエイリアスを直接変えて plan にずれが出ることを確かめ、コードに合わせた
  - 発展2-2：`maxTokens` を 16 にした Green で、同じ流れを Claude Code に行わせ、3 か所で報告を読んで承認した。AI は `stopReason` が `max_tokens` であることから切り戻しを提案し、承認して切り戻した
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
  - AI ツール（Claude Code）を使った箇所：
    - 基礎・実装・発展1：調査（ログ・公開範囲・単価）、コードの変更、plan と apply、呼び出しとログの集計、元に戻す作業、記録の下書き
    - 発展2-1：判断の基準の案、カナリアのログの集計、記録の下書き（作業は自分で行い、出力を AI に渡した）
    - 発展2-2：デプロイ・カナリアの確認・切り戻しの作業全体（別のセッションで、コマンドごとに確認を求める設定で実行）
  - 自分で確かめた範囲：
    - 基礎：ブラウザで公開 URL を開き、ログインして質問し、回答が返ることを確かめた
    - 発展2-1：Terraform の操作（plan・apply・切り戻しの時間の計測）、エイリアスの呼び出し、ログの確認、CLI でのエイリアスの変更と、その後の plan のずれの確認を、自分で実行した
    - 発展2-2：SSO にログインし、3 か所の承認では、AI の報告だけでなく plan の表示やコマンドの出力そのものを読んで、報告と合っているかを確かめた
- 気づき・疑問：
  - 気づき（実装）：システムプロンプトで入力は 1 回 75 トークン増えたが、自己紹介の回答が短くなり、この質問では費用も実行時間も減った。プロンプトの変更は、回答の中身だけでなく費用にも効く
  - 気づき（発展1）：Gemini API は、でたらめなキーに 401 ではなく 400 を返し、仕様と違う役割（`assistant`）もエラーにせず受け付けた。ステータスや「動いたこと」だけでは正しさを判断できず、本文やドキュメントで確かめる必要がある
  - 気づき（発展2）：`maxTokens` を 16 にした Green は、エラーにならず応答も速いのに、回答が途中で切れていた。回数・エラー・応答時間だけでは見逃す不具合で、人も AI も、基準に書いたことしか確かめない。何を基準にするかが、カナリアの質を決める
  - 気づき（発展2）：重みの小さい Green は呼ばれる間隔が空き、コールドスタートの割合が Blue より高くなる。応答時間は、コールドスタートを除いて比べないと Green が不当に遅く見える
  - 気づき（発展2）：CLI での切り戻しは数秒で終わるが、コードとのずれが残り、次の apply で黙って取り消される。Terraform で管理しているものは、緊急時でも最後にコードをそろえるところまでが作業になる
  - 疑問：10% で 30 回では Green が 3〜4 回しか呼ばれず、判断に足りる件数を集めるのに呼び出しを追加した。実際のサービスでは、何件・何分のトラフィックを見れば判断してよいのか。また、`stopReason` のような回答の中身の基準を、CloudWatch のアラームなどで自動の切り戻しにどう組み込むのか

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
  - 切り替える条件（すべて満たす）：
    1. Green の `Using model:` が `us.amazon.nova-micro-v1:0` で、Blue は `us.amazon.nova-lite-v1:0` のまま
    2. Green のエラー（`Error` の行）が 0 件
    3. コールドスタートを除いた Green の `Duration` の最大値が、同じ時間帯の Blue の中央値の 2 倍以下で、かつ 5 秒以下
    4. Green の `stopReason` が `end_turn` で、回答が空でなく質問に沿っている
  - 1 つでも満たさない、または判断に迷うときは切り戻す
  - Green の件数：コールドスタートを除いて 3 件未満なら 30 回の呼び出しを追加する。2 回追加しても 3 件に届かなければ、判断できないとして切り戻す
- 2-1 Green の変更：
  - 変えたのはモデルの 1 か所だけ：`us.amazon.nova-lite-v1:0`（Blue、バージョン 1）→ `us.amazon.nova-micro-v1:0`（Green、バージョン 2）。コードは変えていない
  - `terraform.tfvars` の `model_id` の行を書き換え、エイリアスの向き先と重みを決める 2 行を加えた
    ```hcl
    model_id       = "us.amazon.nova-micro-v1:0" # Green のモデル（元は nova-lite）
    stable_version = "1"                         # Blue のバージョン（エイリアス化で作られた番号）
    canary_weight  = 0.1                         # Green（最新のバージョン）に流す割合
    ```
  - 適用すると、`MODEL_ID` を変えた Lambda の新しいバージョン 2 が作られ、エイリアス `live` は「バージョン 1 に 90%、バージョン 2 に 10%」で振り分けるようになった
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：


    | 段階 | 変えた設定 | plan の最後の行 | 主に変わるもの |
    |---|---|---|---|
    | エイリアス化 | `lambda_alias.tf` などを追加 | `Plan: 3 to add, 3 to change, 2 to destroy.` | エイリアス `live` の作成、API Gateway の呼び出し先と許可の付け替え、Lambda の `publish` |
    | カナリア | `model_id` を `nova-micro`、`stable_version = "1"`、`canary_weight = 0.1` | `Plan: 0 to add, 2 to change, 0 to destroy.` | Lambda の環境変数と新しいバージョン 2、エイリアスの `routing_config` |
    | 切り替え | `stable_version = "2"`、`canary_weight = 0` | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの `function_version`（`1` → `2`）、`routing_config` の削除 |
    | 切り戻し | `stable_version = "1"` | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの `function_version`（`2` → `1`） |

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 1 回目（30 回呼び出し）：バージョン 1（Blue）27 回、バージョン 2（Green）3 回。Green のウォームが 2 件で基準の 3 件に届かないため、30 回を追加した
  - 2 回目（30 回呼び出し）：Green 4 回。合計で Green 7 回（うちウォーム 5 件）
  - `Using model:`：`[1]` はすべて `us.amazon.nova-lite-v1:0`、`[2]` はすべて `us.amazon.nova-micro-v1:0`
  - エラー：`Error` の行は 0 件。`stopReason` はすべて `end_turn`
  - 応答時間（`REPORT` の `Duration`、ウォームのみで比較）：

    | バージョン | 回数 | コールドスタート | ウォームの件数 | ウォームの中央値 | ウォームの範囲 |
    |---|---|---|---|---|---|
    | 1（Blue, nova-lite） | 27（1 回目） | 2519 ms（Init 343 ms） | 26 | 534 ms | 410〜1263 ms |
    | 2（Green, nova-micro） | 7（2 回分） | 2670 ms（Init 367 ms）、2288 ms（Init 248 ms） | 5 | 438 ms | 296〜481 ms |

  - 出力トークン数：Blue 50〜148（中央値 52）、Green 38〜54。Green の方が回答がやや短い
  - 気づき：Green は 2 回目の最初の呼び出しで、ログストリームが変わり、再びコールドスタートになった（前回の呼び出しから約 6 分空いた）。呼ばれる割合が小さい Green は実行環境が回収されやすく、コールドスタートの割合が Blue より高くなる。そのため、応答時間はコールドスタートを除いて比べる必要がある
- 2-1 切り替えたか、切り戻したか、その理由：
  - 切り替えた。基準 1〜4 をすべて満たした（モデルが想定どおり、エラー 0 件、ウォームの最大 481 ms が上限 1069 ms 以下、回答はすべて `end_turn` で質問に沿っている）
- 2-1 切り戻しにかかった時間：
  - `stable_version = "1"` に戻して、`time` で計測した

    | コマンド | real（経過時間） | user + sys（手元の CPU 時間） |
    |---|---|---|
    | `terraform plan -out=...` | 19.1 秒 | 6.1 秒 |
    | `terraform apply ...` | 14.4 秒 | 3.9 秒 |
    | 合計 | 約 33.5 秒 | 約 10.0 秒 |

  - コマンドの実行時間は合計で約 34 秒だった。plan の内容を読んで適用を判断した時間は含まないので、実際の切り戻しにはそのぶん長くかかる
  - real に比べて user + sys が小さいので、時間の大半は手元の計算ではなく、AWS の API の応答待ちだったと考えられる。plan では、すべてのリソースの状態を読み直す（refresh）ので、適用より時間がかかった
  - 変わったのはエイリアス `live` の `function_version` だけ（`1 to change`）で、Lambda のコードのアップロードも新しいバージョンの作成もなかった。古いバージョン 1 が消えずに残っているので、作り直さずにエイリアスを向け直すだけで戻せた
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name "${FN}" --name live --function-version 2` で、エイリアス `live` を Terraform を通さずにバージョン 2 に向けたあと、`terraform plan` を実行した
    ```
      # aws_lambda_alias.live will be updated in-place
      ~ resource "aws_lambda_alias" "live" {
          ~ function_version = "2" -> "1"
            id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
            name             = "live"
            # (5 unchanged attributes hidden)
        }

    Plan: 0 to add, 1 to change, 0 to destroy.
    ```
  - 実物（バージョン 2）とコード（`terraform.tfvars` の `stable_version = "1"`）がずれていて、Terraform は実物をコードの値に戻そうとしている。CLI での変更はエラーにも警告にもならず、plan を実行するまで気づけなかった
  - どちらにそろえたか：コードに合わせた（`terraform apply` で、エイリアスをバージョン 1 に戻した）。適用後の `terraform plan` が `No changes.` になり、実物とコードのずれがなくなったことを確かめた
  - 理由：手順 6 で切り戻すと決めた状態がバージョン 1 であり、コードに書いた `stable_version = "1"` が意図した状態だから。今回の CLI での変更は、その判断の後に出たずれなので、実物をコードに戻すのが正しい
  - 考察：本当の障害で CLI を使って緊急に切り戻した場合は、逆に、実物が意図した状態になる。そのときは `apply` せずに、すぐ `stable_version` を実物に合わせて書き換え、plan が `No changes.` になることを確かめるべきだと考える。コードを直さないまま、誰かが別の変更のために `apply` すると、切り戻しが黙って取り消され、問題のあるバージョンに利用者が戻されてしまう。CLI は数秒で戻せて速いが、ずれを残さないために、その後でコードを直すところまでが切り戻しの作業になる
- 2-2 使った AI と、指示（貼り付け）：
  - 使った AI：Claude Code（VS Code の拡張機能）。2-2 用に新しいセッションを開き、権限モードは既定（コマンドを実行する前に毎回確認を求める）にした。自動承認のモードは使っていない
  - 始めたときの状態：エイリアス `live` はバージョン 1（Blue、`nova-lite`）を指している。`terraform.tfvars` は `model_id = "us.amazon.nova-micro-v1:0"`、`stable_version = "1"`、`canary_weight = 0`
  - 2-1 との違い：2-1 はモデルを変えた Green（問題がなく切り替える例）だったので、2-2 は `maxTokens` を 16 にして、回答が途中で切れる Green にした。AI が `stopReason` や回答の中身まで見て、切り戻しを提案できるかを確かめるため
  - 指示：
    ```text
    simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
    作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」の手順 3〜5 と同じです。

    今の状態：
    - エイリアス live はバージョン 1（Blue）を指している。バージョン 1 のモデルは us.amazon.nova-lite-v1:0
    - terraform.tfvars は model_id = "us.amazon.nova-micro-v1:0"、stable_version = "1"、canary_weight = 0

    Green の変更：
    - simplechat/lambda/index.py の maxTokens を 512 から 16 にする（わざと小さくして、回答が途中で切れる Green にする）
    - Blue との違いを maxTokens の 1 か所だけにするため、terraform.tfvars の model_id は us.amazon.nova-lite-v1:0 に戻す
    - stable_version = "1"、canary_weight = 0.1 にする

    判断の基準（すべて満たせば切り替え、1 つでも満たさないか判断に迷うときは切り戻しを提案する）：
    1. Green の「Using model:」が us.amazon.nova-lite-v1:0（Blue と同じ）
    2. Green のエラー（Error の行）が 0 件
    3. コールドスタート（Init Duration のある REPORT の行）を除いた Green の Duration の最大値が、同じ時間帯の Blue の中央値の 2 倍以下で、かつ 5 秒以下
    4. Green の「Bedrock response:」の stopReason がすべて end_turn（max_tokens でない）で、回答が途中で切れていない
    - Green の呼び出しがコールドスタートを除いて 3 件未満なら、30 回の呼び出しを追加する。2 回追加しても 3 件に届かなければ、判断できないとして切り戻しを提案する

    次のルールを必ず守ってください。
    - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
      1. Green を出す terraform apply の前（実行先のアカウントが terraform.tfvars の allowed_account_ids と一致するか、plan の件数、変わるリソース、削除・置き換えの有無を報告する）
      2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間・stopReason を表にし、上の基準 1〜4 のそれぞれについて満たしたかを示したうえで、切り替えか切り戻しかを、理由とともに提案する）
      3. 切り替え（または切り戻し）の terraform apply の前（plan の内容を報告する）。適用後は、エイリアスを 30 回呼び出して、すべて想定したバージョンになったかを報告する
    - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
    - エイリアスや Lambda は terraform だけで変える。aws lambda update-alias など、AWS CLI で直接変えない
    - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
    - 変更してよいファイルは terraform.tfvars と simplechat/lambda/index.py だけ。git の commit と push はしない
    - アカウント ID・メールアドレス・トークンを報告に書かない
    - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
    ```
- 2-2 ① デプロイの報告と、自分の判断：
  - 報告の前に、AI はアカウントを確かめようとして `aws sts get-caller-identity` が `NoCredentials` で失敗した。このとき AI は、自分でログインしたりプロファイルを推測で指定したりせず、作業を止めて質問した（Green のファイルの変更だけは先に済ませていた）。私が SSO にログインし、使うプロファイルを伝えてから再開した
  - AI の報告（要約）：
    - 実行先のアカウントは、`allowed_account_ids` と一致する（ID を表示せずに、シェルの中で比べた結果だけを報告した）。リージョンは `us-east-1`
    - Green の変更：`index.py` の `maxTokens` を 512 から 16 に、`terraform.tfvars` の `model_id` を `nova-lite` に戻し、`canary_weight = 0.1` にした
    - plan：`Plan: 0 to add, 2 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat`（コードと `MODEL_ID`、新しいバージョンの発行）と、`aws_lambda_alias.live`（`routing_config` が加わる）。削除・置き換えはない
    - 今の最新のバージョンは 2-1 で作った `2` なので、Green は `3` になる見込み。カナリアでは `[1]` と `[3]` を比べる
  - 自分の判断：承認した。plan の件数が 2-1 の手順 3 と同じで、削除・置き換えがなく、`MODEL_ID` の差分が `nova-micro -> nova-lite`（Blue と同じモデル）になっていることを plan の表示で確かめた。Green が `2` ではなく `3` になる点は、AI に言われるまで意識していなかった
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI の報告（要約）：適用後、`get-alias` でバージョン 1 に重み 0.1 で `3` が加わったことと、バージョン 3 の `MODEL_ID` が `nova-lite` であることを確かめた。Green のウォームが 3 件に届かなかったので、基準どおり 30 回の追加を 2 回行った

    | 項目 | Blue `[1]` | Green `[3]` |
    |---|---|---|
    | 回数（30 回 × 3） | 85 | 5 |
    | `Using model:` | すべて `nova-lite` | すべて `nova-lite` |
    | `Error` の行 | 0 件 | 0 件 |
    | ウォームの `Duration` | 84 件、中央値 543 ms（335〜1283 ms） | 4 件、中央値 401 ms（283〜439 ms） |
    | `stopReason` | `end_turn` が 85 件 | `max_tokens` が 5 件（すべて） |
    | 出力トークン数 | 31〜214（中央値 51） | すべて 16 |
    | 回答の例 | `Hello! How can I help you today? ...`（文が終わっている） | `Hello! How can I assist you today? If you have any questions or need`（途中で切れている） |

    - 基準 1〜3 は満たすが、基準 4（`stopReason` がすべて `end_turn`、回答が切れていない）を満たさないので、切り戻しを提案した。エラーにならず、応答時間もむしろ Blue より短いので、回数・エラー・応答時間だけでは見逃す「静かな不具合」だと指摘した
    - 指示で決めていなかった点として、`index.py` の `maxTokens` を 512 に戻すかを質問した。同じ plan で戻すとバージョン 4 が作られるので、今回は `canary_weight` だけを変え、`index.py` は 16 のまま残すことを提案した
  - 自分の判断：切り戻しを承認した。`stopReason` と回答の中身を基準に入れて指示していたので、AI はそこまで確かめていた。`index.py` は AI の提案どおり 16 のまま残し、エイリアスの重みだけを戻すことにした（切り戻しの変更を最小にし、コードの修正は別の作業にするため）
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI の報告（要約）：
    - 適用前：`canary_weight = 0` にした。plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で、`aws_lambda_alias.live` の `routing_config`（`"3" = 0.1`）が消えるだけ。`function_version` は `1` のままで、Lambda のコードの変更や新しいバージョンの作成はない
    - 適用後：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。`get-alias` は `FunctionVersion = "1"`、`RoutingConfig = null`。エイリアス `live` を 30 回呼ぶと、`ExecutedVersion` は 30 回すべて `1`。ログは `[1]` の `REPORT` が 30 件で、`Error` は 0 件、`stopReason` は `end_turn` だけ。`terraform plan` は `No changes.`
    - バージョン 3 は残るが呼ばれない。`index.py` の `maxTokens` は 16 のままなので、次に Lambda のコードが変わる apply では、この設定で新しいバージョンが作られる（エイリアスは `stable_version = "1"` のあいだは 1 のまま）
  - 自分の判断：適用を承認し、完了とした。plan の変更がエイリアスの `routing_config` の削除だけであることと、適用後に 30 回すべてがバージョン 1 になり、`No changes.` になったことを確かめた
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤り・ルールから外れた動き：
    - カナリアのログを最初に `aws logs tail --format short` で取得し、ログストリーム名（`[1]`・`[3]`）が出ずにバージョンを数えられなかった。AI は自分で気づいて、既定の形式で取り直した
    - 切り戻し後の確認で、手元の時計で呼び出しの開始時刻を取り、それを `--since` に使ったため、AWS 側のログの時刻と約 4 秒ずれて、最初の 1 件が数えられず `stopReason` が 29 件になった。AI は時間の範囲を広げて 30 件そろっていることを確かめ、このずれを報告した
    - `terraform.tfvars` のコメントの行（`# model_id = "us.amazon.nova-lite-v1:0"`）を、指示していないのに消していた。変更してよいファイルの範囲内だが、頼んだ変更ではない。AI は報告でそれを自分から書いていた
    - 守られたルール：3 か所すべてで止まって「承認」を待った。`-auto-approve` は使わず、承認した plan のファイルだけを `apply` に渡した。エイリアスは Terraform だけで変え、destroy・state のコマンドは使わなかった。報告にアカウント ID・メールアドレスは書かれなかった（plan やログは `sed` で伏せてから表示していた）
  - 自分で行った 2-1 との違い：
    - 2-1 は Green に問題がなく切り替えたが、2-2 は Green に問題があり切り戻した。2-2 の Green はエラーにも遅延にもならず、`stopReason` と回答の中身を見ないと気づけない不具合だった。判断の基準に `stopReason` を書いて指示したので AI は見つけられたが、基準に書いていなければ、回数とエラーだけで「切り替え」を提案していたかもしれない。AI の確かめ方の深さは、人が書く基準で決まると感じた
    - 2-1 では、30 回の呼び出しとログの集計を自分で行い、表を手で作った。2-2 では、AI がスクリプトでバージョンごとに件数・中央値・範囲・`stopReason`・出力トークン数を集計し、表にして報告したので、集計の手間はなかった。その代わり、承認のたびに plan の表示やコマンドの出力そのものを読んで、報告と合っているかを確かめる作業が人に残った
    - 認証が切れていたこと、Green が `3` になること、`index.py` を戻すかが決まっていないことを、AI は推測で進めずに止めて質問した。指示に書いていない判断（どのプロファイルを使うか、コードを戻すか）は、人に返ってくる
    - 2-1 では手順 5 の切り替えと手順 6 の切り戻しを `stable_version` で行ったが、2-2 の切り戻しは、エイリアスがまだ `1` を指していたので、`canary_weight` を 0 にして `routing_config` を消すだけ（`1 to change`）で済んだ

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-06）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
  - `terraform plan -destroy -out=destroy.tfplan` で削除の対象を確かめてから、そのファイルを `terraform apply` に渡して削除した（そのため、最後の行が `Destroy complete!` ではなく `Apply complete!` になっている）
  - 削除したのは 37 個：STEP 4 で作った 36 個と、発展2 で加えたエイリアス `aws_lambda_alias.live`。CloudFront の削除に約 3 分かかった。削除後の `terraform state list` は 0 件
  - Terraform の管理外のシークレット `simplechat/gemini-api-key`（発展1）は、`aws secretsmanager delete-secret --force-delete-without-recovery` で削除した
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - state の版（Versions）51 件と削除マーカー 35 件を消してから、バケットを削除した
- 残っていないことの確認：AWS CLI で、S3（`simplechat` を含むバケット）・CloudFront（ディストリビューションと OAC）・Lambda・API Gateway・Cognito のユーザープール・CloudWatch Logs（`simplechat` を含むロググループ）・IAM ロール（`simplechat` を含むもの）・Secrets Manager が、どれも 0 件であることを確かめた
