# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
　ツール名：'glossary_search_glossary'
　説明文は、'--mcp　なし'の場合より長くなっていた
　引数は、' {"query": {"type": "string"}}'から' {"query": {"title": "Query", "type": "string"}}'となり、増えた。
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：'glossary_search_glossary({'query': '3レベル'})'が呼ばれた。'requests'と明示された出力はなかった。[usage]に「モデル応答　2回」と出力された。
- MCP サーバーに公開したツールと、その説明文：
　公開したツール：`glossary_get_lecture_summary`
　説明文：指定した回（1始まりの整数）の講義の要点を返す。
　「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。

- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：　glossary_search_glossary
　引数: {"query": {"title": "Query", "type": "string"}}
　glossary_get_lecture_summary
　引数: {"lecture": {"title": "Lecture", "type": "integer"}}　glossary_search_glossary
　fetch_fetch
　引数：{'url': 'https://modelcontextprotocol.io/'}

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - MCPサーバーをstdioではなく、Streamable HTTPで起動した。
  　stdioではエージェントがサーバーをサブプロセスとして起動し、標準入出力で通信する。ポートを使わない。
  　Streamable HTTPではサーバーを手動で起動し、ポート8000で待ち受ける。クライアントは http://127.0.0.1:8000/mcp に接続し、HTTPで通信する。
  - app/mcp_servers.json の glossary をURL接続に変更した
  - 同じ質問をHTTP経由で実行した
  - app/tools.py の get_lecture_summary の説明文を変更した
  - サーバーを再起動し、変更前後のツール一覧を確認した
- 結果：
  - サーバー再起動前は、変更前の get_lecture_summary の説明文が表示された
  - サーバー再起動後は、変更後の説明文が表示された
- 気づき・疑問：
  - サーバー起動中に説明文を変更すると、古い説明文が表示される結果となった。説明文の変更を反映するにはサーバーの再起動が必要だった
