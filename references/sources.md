# 出典一覧

本文の `[S番号]` はこの表の ID です。公式ページは取得日の時点で本文を読んで確かめた物だけを使っています。画面の名前や規約は変わるので、使う前に公式の最新ページで確かめてください。

| ID | 種別 | 名前 | URL・所在 | 取得日 | 使った所 |
|---|---|---|---|---|---|
| S1 | 公式 | YouTube ヘルプ「動画の文字起こしを表示する」 | https://support.google.com/youtube/answer/15930243?hl=ja | 2026-12-07 | reference 文字起こしの貼り方・knowledge URLだけのとき |
| S2 | 公式 | YouTube ヘルプ「自動字幕起こし機能を使用する」 | https://support.google.com/youtube/answer/6373554?hl=ja | 2026-12-07 | knowledge 誤変換の扱い・落とし穴2 |
| S3 | 公式 | YouTube ヘルプ「動画のチャプター」 | https://support.google.com/youtube/answer/9884579?hl=ja | 2026-12-07 | knowledge 時刻の印・reference 区切り方 |
| S4 | 公式 | NotebookLM ヘルプ「Gemini Notebook でチャットを使用する」 | https://support.google.com/notebooklm/answer/16179559?hl=ja | 2026-12-07 | knowledge 根拠は本文だけ・印から元に戻る |
| S5 | 公式 | Claude Platform Docs「Reduce hallucinations」 | https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations | 2026-12-07 | knowledge 話されていないと言う・引用の無い要点を消す・本文外の補足 |
| S6 | 公式 | Claude Platform Docs「Prompting best practices」の Long context prompting | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/long-context-tips | 2026-12-07 | knowledge 長い本文は引用を先に抜く・区切りメモ |
| S7 | 公的 | 文化庁「著作権テキスト 令和7年度版」（引用 第32条の条件） | https://www.bunka.go.jp/seisaku/chosakuken/seidokaisetsu/pdf/94283401_01.pdf | 2026-12-07 | knowledge 人に見せる・投稿するときの注意・させないこと7 |
| S8 | 原典 | Nielsen Norman Group「Inverted Pyramid: Writing for Comprehension」 | https://www.nngroup.com/articles/inverted-pyramid/ | 2026-12-07 | knowledge 1行要約を先に置く理由 |
| S9 | 上流 | 上流の原本（比較）：動画を見て質問に答える手順書・動画の文字起こしの手順書 | 非公開（比較のみ） | 2026-12-07 | benchmark 上流・knowledge 長い動画の扱い |
| S10 | 上流 | 上流の共通ナレッジ（要点）：講義の要約字幕の判断基準 | 非公開（要点のみ）上流 commit 763e29863e | 2026-12-07 | knowledge 雑談・告知を省く・ぼかしを断定にしない・誤変換を推測で直さない |
| S11 | 講義 | スクール講義（要点）：長い文章や動画を要約して質問する | 非公開（要点のみ） | 2026-12-07 | knowledge 現場の要点 |
| S12 | 講義 | 共通ナレッジ（要点）：書く前の内容設計 | 非公開（要点のみ） | 2026-12-07 | knowledge 現場の要点（足りない所は一般論で埋めない） |
| S13 | 補助 | 公開スキル「youtube-summarizer」（claude-superskills・MIT） | https://github.com/ericgandrade/claude-superskills | 2026-12-07 | benchmark 上位の事例 |
| S14 | 補助 | 他講座の資料（考え方の比較のみ） | 非公開（比較のみ） | 2026-12-07 | benchmark おさる式 |

- 使った所が無かった物: 配色・ブランド・発信戦略の共通ナレッジ（索引には出たが、要約の手順には関係が無いため読んでいない）
- 確かめられなかった物（本文では数値や画面名を断定しない）: スマホのアプリでの文字起こしの出し方（S1 の本文では、パソコンとスマホの手順が分けて書かれていなかった）
