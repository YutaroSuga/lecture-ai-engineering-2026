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
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
