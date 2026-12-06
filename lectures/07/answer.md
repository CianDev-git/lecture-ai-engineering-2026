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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::():role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "EQVRUXLV3IQPQ"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T12:59:08.961000+00:00 2026/12/06/[$LATEST]8ce481d28f254e76a85314e57f48371a Using model: us.amazon.nova-lite-v1:0
2026-12-06T12:59:11.778000+00:00 2026/12/06/[$LATEST]8ce481d28f254e76a85314e57f48371a Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）とQLoRA（Quick Low-Rank Adaptation）は、大規模言語モデルの微調整を効率的に行うための技術です。LoRAは基本的なアイデアを提供し、QLoRAはそのアイデアをさらに発展させたものです。\n\n### LoRA（Low-Rank Adaptation）\n\nLoRAは、大規模言語モデルの微調整を効率的に行うための技術です。低ランク近似を通じて、計算コストやストレージを削減します。LoRAは、既存のモデルの重みに低ランク行列を追加することで、新しいタスクに適応させます。\n\n### QLoRA（Quick Low-Rank Adaptation）\n\nQLoRAはLoRAのアイデアをさらに発展させたものです。QLoRAは、LoRAの効率性を向上させるためにいくつかの改善点を導入しています。\n\n#### 主な改善点\n1. **効率的な最適化**: QLoRAは効率的な最適化アルゴリズムを採用しており、学習過程での高速な収束を可能にします。\n2. **バッチ処理の最適化**: QLoRAはバッチ処理の最適化を行い、大規模データセットでの学習を効率化します。\n3. **メモリ使用量の削減**: QLoRAはメモリ使用量を削減するテクニックを採用しており、限られたリソースでの高速な学習を可能にします。\n\n### 応用例\n- **特定のタスクにモデルを適応させる場合**: LoRAとQLoRAは、特定のタスクにモデルを適応させる場合に非常に有効です。\n- **データが少ない状況でモデルの性能を向上させる場合**: LoRAとQLoRAは、データが少ない状況でもモデルの性能を向上させるのに役立ちます。\n- **リソースが限られた環境でモデルを効率的に使う場合**: LoRAとQLoRAは、計算コストやストレージを削減することで、リソースが限られた環境でも効率的にモデルを使用できます。\n\n### 実装例\n\n以下はQLoRAの実装の基本的な考え方を示すコード例です。\n\n```python\nimport torch\nimport torch.nn as "}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 527, "outputTokens": 512, "totalTokens": 1039, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：

いつも利用するようなChatGPTのようなサービスを、今まではターミナルからAPIをよんで出力させていたが、構成を理解すれば簡単にアプリケーションとしてデプロイできると感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：出力の内容からまとめて記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

時刻：2026-12-06T12:59:08.961000+00:00

利用したモデル：us.amazon.nova-lite-v1:0

トークン数："inputTokens": 527, "outputTokens": 512, "totalTokens": 1039

実行時間：Duration: 2838.22 ms      Billed Duration: 2839 ms

公開範囲：allowed_emailsに入っているユーザーのみ、ログインしないとAPIを呼んでも値が返らない

構成：
- CDN
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
- ストレージ
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
- 認証基盤
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
- トークン検証
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
- アプリの実行
data.archive_file.chat_lambda
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
- ログ
aws_cloudwatch_log_group.chat_lambda

月額換算：
利用者100人

一日20回

15日

100*20*15=30000回

(30000*527tokens/1000000) * 0.30USD + (30000*512tokens/1000000) * 2.50USD = 43.143USD

- AI ツールを使った箇所と、自分で確かめた範囲：

全て自分で確かめた

- 気づき・疑問：

トークン検証に大量のstateがある。

逆に一番多そうなアプリの実行は少ない。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-(Account ID)-us-east-1 を削除しました。
