# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
  - fetch サーバーを足すと、ツールの説明文に、元々ネットに接続できなかったが今は接続できる、というモデルの判断を変える文章が含まれていた。外部の MCP サーバーを足すと、その作者が書いた文章がそのままモデルへの指示として入るので、提供元を確認してから足す必要があると分かった。
  - STEP 3 では URL を読んだあと、頼んでいない用語集の検索も呼ばれた。ツールが増えると、モデルは関係がありそうなツールを自分から追加で呼ぶ。
  - 入力トークンが STEP 2 の 715 から STEP 3 で 10,301、STEP 4 で 11,047 に増えた。ページ本文や検索結果がそのままコンテキストに入るためで、ツールの結果を必要な分だけ返す設計が大事だと実感した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を1行書き足し、get_lecture_summary を MCP のツールとして公開した。エージェント側（app/mcp_agent.py と app/mcp_servers.json）は変えていない。
- 結果：
  - --list-tools の一覧に glossary_get_lecture_summary が増え、ツールが7個から8個になった。
  - 第2回では何を学びますか？と質問すると、glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回の要点（ファインチューニングと LoRA）をもとに回答した。モデル応答は2回、入力は 5,942 tokens だった。
  - uv run pytest -q は 21 passed だった。
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツールの一覧を問い合わせるので、サーバー側を1行直すだけで、エージェントを変えずに新しいツールが使えた。ツールの修正が1か所で済むという MCP の利点を確かめられた。
  - モデルは質問の第2回から、引数の lecture を整数の 2 に自分で変換していた。型ヒントと説明文がそのままツールの定義になるので、関数の書き方がモデルの使いやすさに直結すると分かった。
  - 疑問：ツールが増えるほど説明文が毎回コンテキストに入る。どのくらいの数から、講義の Part 3 にあったツール検索に切り替えるべきなのか知りたい。