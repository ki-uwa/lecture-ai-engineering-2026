# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`：E2N8OMPTKBRVJH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
  Using model: us.amazon.nova-lite-v1:0
  Bedrock response: {"output": {"message": {"content": [{"text": "１から１０までの数字を足すと、次のようになります。\n\n１＋２＋３＋４＋５＋６＋７＋８＋９＋１０＝５５\n\nつまり、１から１０までの数字を足すと５５になります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 47, "outputTokens": 60, "totalTokens": 107, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  REPORT RequestId: b0f88079-aaf7-4bce-95e4-3397960a6599      Duration: 2872.00 ms    Billed Duration: 3227 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 354.93 ms

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の手順に沿ってAWS環境を構築し、ログイン後のチャット応答、未ログイン時のAPIの401応答、Lambdaログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  動作：質問に回答が返ることを確認した。ログではモデル us.amazon.nova-lite-v1:0、入力47トークン・出力60トークン、Lambdaの実行時間2,872msを確認した。実行時刻：2026-12-13 18:28:46 UTC。
  公開範囲：画面のURLは開けるが、チャット利用にはCognitoログインが必要。サインアップは無効で、allowed_emails のアドレスだけがログインできる。未認証APIは401を返した。
  構成：画面はCloudFrontから配信し、画面ファイルはS3に保存する。ログイン認証はCognitoが行い、登録したメールアドレスの利用者だけが使える。API Gatewayがチャットのリクエストを受け取り、Lambda（aws_lambda_function.chat）が処理する。LambdaはBedrockのAmazon Nova Liteを呼び出し、その権限は aws_iam_role_policy.chat_lambda_bedrock で設定されている。実行ログはCloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）に保存する。Terraform state用のS3バケットは、画面ファイル用のS3とは別にある。
  月額試算：利用者100人、一人一日あたりの質問回数100回、月20日勤務と想定。100×100×20＝200,000回／月。入力47トークン、出力60トークンとして、200,000×（0.06×47＋0.24×60）/1,000,000＝3.444ドル（料金は、以下のURLで確認：https://aws.amazon.com/jp/bedrock/pricing/）。単価は100万トークン当たり。推論のみの試算。他のAWSサービス料金を含まず、無料利用枠も差し引いていない。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilotとのチャットで、教材の手順やAWS・Terraformの用語の説明、コマンドのエラー対応、提出記録の確認を受けた。コマンドの実行とファイルへの記入は自分で行った。確認事項は、確認すべき場所をガイドしてもらいながら自分の目で確認した。
- 気づき・疑問：月額試算は、今回１回分のトークン数を使用して行ったが、会話を続けるとトークン数が増えるので、推計はかなり難しいと感じた。実際に運用してみないと、精度の高い推計は困難なのではないか。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-111111111111-us-east-1 を削除しました。
