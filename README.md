# shinyay Studios

> **Directed by you. Crewed by Copilot.**  
> 監督はあなた。制作は Copilot。

**shinyay Studios** は、学習・調査・コンテンツ制作に合わせて GitHub Copilot の機能を拡張するツール集です。たとえば、プログラミングを学ぶときは、Copilot が一段階ずつ実装し、次に何を試すかは自分で決めます。デモ動画を作るときは、字幕の調整を Copilot に任せて、どの操作をどう見せるかに集中できます。

## Stage 一覧

**Stage 番号**を選ぶとこのページの機能概要に、**Studio 名**を選ぶと各リポジトリに移動します。番号は作成順です。使う順番は決まっていません。

| Stage | Studio | こんなときに | 提供形態 |
| :--- | :--- | :--- | :--- |
| [Stage 01](#stage-01-copilot-learning-studio) | [Copilot Learning Studio](https://github.com/shinyay/copilot-learning-studio) | コードと実行結果を見比べながらプログラミングを学びたい | VS Code 拡張機能 |
| [Stage 02](#stage-02-audio-studio) | [Audio Studio](https://github.com/shinyay/audio-studio) | 調査レポートを耳で聞いたり、クイズで復習したりしたい | Copilot App 拡張機能 |
| [Stage 03](#stage-03-demo-video-studio) | [Demo Video Studio](https://github.com/shinyay/demo-video-studio) | アプリの操作を日英の字幕付き動画で紹介したい | Copilot プラグイン |
| [Stage 04](#stage-04-roadmap-horizon-studio) | [Roadmap Horizon Studio](https://github.com/shinyay/roadmap-horizon-studio) | GitHub のリリース予定とその変更点を社内で共有したい | Copilot プラグイン |
| [Stage 05](#stage-05-vs-code-roadmap-studio) | [VS Code Roadmap Studio](https://github.com/shinyay/vscode-roadmap-studio) | VS Code の新機能について、使えるようになった時期と今後の計画を知りたい | Copilot プラグイン |

導入手順、必要な権限、詳しい使い方は各リポジトリの README にあります。リンク先は非公開のため、それぞれのリポジトリにアクセスできるアカウントでサインインしてください。

## 各 Studio でできること

### Stage 01: Copilot Learning Studio

**Copilot 学習スタジオ**では、作りたいアプリを伝えると、Copilot が一段階だけ実装して止まります。VS Code 上で、変更したコードと行ごとの解説を読みながら、実際の起動ログや HTTP の応答を確認できます。学習の記録が残るので、前の段階と比べたり、途中から再開したりできます。

> **依頼例**　Spring Boot で、`/hello` にアクセスすると挨拶を返すアプリを作りたい。まずは起動するところまで進めて。

### Stage 02: Audio Studio

**音声スタジオ**は、Copilot の回答や手元の資料を、日本語・英語の解説、対話、クイズに変えます。台本の数値や条件を原稿と照らし合わせ、Azure AI Speech で音声を合成します。資料を更新したときは、前の版から変わった部分だけを聞き直せます。

> **依頼例**　このレポートを日本語の対話形式で解説して。最後に、要点を振り返るクイズを入れて。

### Stage 03: Demo Video Studio

**Demo Video Studio** は、アプリの操作を OBS Studio で録画し、不要な場面をカットして、日本語と英語の字幕を付けます。画面に映ったメールアドレスなどを OCR で検出して隠します。構成を決めるとき、試し撮りの後、完成版の検査後に、利用者が内容を確認して次に進みます。

> **依頼例**　Copilot 学習スタジオで、最初の指示から HTTP の応答を確認するまでを録画して。日本語版と英語版で同じ映像を使いたい。

### Stage 04: Roadmap Horizon Studio

**Roadmap Horizon Studio** は、GitHub のリリース計画と変更履歴を、公開済みの Changelog と照らし合わせます。今後の予定と実際に提供が始まった機能を区別し、社内向けの報告書や機能別の解説資料にまとめます。前回の調査結果があれば、予定が変わった項目も追えます。

> **依頼例**　次の四半期に GitHub で提供予定の機能をまとめて。前回の調査から予定が変わったものを先に知りたい。

### Stage 05: VS Code Roadmap Studio

**VS Code Roadmap Studio** は、VS Code のリリースノートや公式ドキュメント、開発計画をもとに、同じ機能がバージョンごとにどう変わったかを追います。情報源によって提供状況や利用条件の説明が違う場合は、その違いを明記し、日本語と英語の解説書やスライドにまとめます。

> **依頼例**　直近の VS Code のリリースで、実験段階からプレビューに移った機能を調べて。今後の計画とは分けて説明して。

## Studio を組み合わせる例

**VS Code の新機能を、ナレーション付きのデモで紹介する場合**

1. **Stage 05** で、すでに使える機能と利用条件を調べ、デモ用の VS Code プロファイルを用意します。
2. **Stage 03** で、実際の操作を録画し、見せたい場面に字幕を付けます。
3. **Stage 02** で、字幕に合わせてナレーションの台本を作ります。利用者が言語ごとに承認した音声を **Stage 03** に取り込み、字幕に合わせて配置します。

[Stage 一覧に戻る](#stage-一覧)
