# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url':'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics':['general'], 'search_phrase': 'Amazon S3 versioning overview})
- 気づき・疑問：気づいた点として、mcp_servers.jsonに何かしらの付け加えをすることによってターミナルでの表示にもその分の出力の違いが確認できること。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：'app/mcp_server.py'に'server.tool()(tools.get_lecture_summery)'を追加。
- 結果：'glossary_get_lecture_summary'がツール一覧に追加され、「第二回では何を学びますか」という質問で呼び出される動作を確認した。後に'uv run pytest -q'にてテスト成功。
- 気づき・疑問：サーバ側にて関数をツール化することによってそのツールがエージェントから生かせることが理解できた。
