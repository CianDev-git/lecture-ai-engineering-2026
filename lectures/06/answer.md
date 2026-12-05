# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：

aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})

aws_aws___search_documentation({'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service', 'topics': ['general']})

glossary_search_glossary({'query': 'Amazon S3'})

- 気づき・疑問：

関連する回を表示するよう指示しているため、用語集から見つからなかったとしても「第一回」のように回答する

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加
- 結果：uv run python -m app.mcp_agent --list-toolsを実行した時に[glossary_get_lecture_summary]が増える
- 気づき・疑問：

非常に簡単にMCPサーバーにツールを増やすことができる。
