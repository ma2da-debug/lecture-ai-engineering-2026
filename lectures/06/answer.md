# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足した。エージェント側（app/mcp_servers.json・app/mcp_agent.py）は変えていない。git status で変更が app/mcp_server.py だけであることを確認した。
- 結果：`--list-tools` で、モデルに見えるツールが1個から2個になり、glossary_get_lecture_summary（引数 lecture: integer）が増えた。「第2回では何を学びますか？」と質問すると `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点（ファインチューニングとLoRA）をもとに回答した。モデル応答は2回、入力1,274トークン。`uv run pytest -q` は21件すべて通った。
- 気づき・疑問：エージェントは起動のたびにサーバーへツール一覧を問い合わせるので、サーバー側に1行足すだけで、エージェントのコードを変えずにツールが増えた。第3回のように agent.py に直接登録する方法と比べると、MCP なら同じツールを他のソフトウェアからも使える。一方で、サーバーにツールを足すとエージェントの動きも勝手に変わるので、どのツールを公開するか（権限）はサーバー側で管理する必要があると感じた。疑問：回答の最後に「第2回」という余分な一行が出た。ツールの結果を受けた後の出力の崩れなのか、気になった。

