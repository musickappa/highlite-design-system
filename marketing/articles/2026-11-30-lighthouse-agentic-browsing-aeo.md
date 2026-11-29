# 「検索で上位」から「AIに推薦される」へ ― ChromeのLighthouseとCloudflareが同時に動いた"エージェント対応"という新基準

*Highliteトレンド記事 #134 | 2026-11-30 | テーマ: Webデザイン最新手法・UI/UXトレンド*
*ソース: [Chrome for Developers「A developer toolkit to make your website agent-ready」](https://developer.chrome.com/blog/agent-ready-toolkit) / [Chrome「Lighthouse agentic browsing scoring」](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) / [Chrome「New in DevTools - December 2026」](https://developer.chrome.com/blog/new-in-devtools-december-2026) / [Chrome「AI: WebMCP origin trial」](https://developer.chrome.com/blog/ai-webmcp-origin-trial) / [Cloudflare Blog「From ranking to recommended: get your site ready to thrive in the age of AI agents」](https://blog.cloudflare.com/aeo/) / [@IT「無料でWebサイトの『AIエージェント対応度』を評価 Cloudflareが新ツール公開」](https://atmarkit.itmedia.co.jp/ait/spv/2606/03/news057.html) / [Classmethod「ChromeのLighthouseにAgentic Browsingカテゴリが追加されたのでchrome-devtools-mcpから動かして中身を見てみる」](https://dev.classmethod.jp/articles/lighthouse-agentic-browsing-mcp-audit/) + Web横断調査(直近30日中心)*

---

## 結論サマリー(3行)

1. Googleは2026年6月、Webサイトの監査ツール「Lighthouse」に新カテゴリ「Agentic Browsing(エージェントによる閲覧)」を追加。AIエージェントがサイトを正しく操作できるかを測る指標が、SEO・パフォーマンスと並ぶ"第4の評価軸"になりつつある。
2. 同時期にCloudflareもダッシュボードに「Agent Readiness」と「AEO(Answer Engine Optimization)」機能を追加。Cloudflare Radarの調査では、robots.txtを設置するサイトは78%とほぼ標準化している一方、AIエージェント向けのMarkdown配信に対応するサイトはわずか**3.9%**にとどまる。
3. 新カテゴリはまだ0〜100点の確定スコアではなく「合否シグナル」の段階。だが"検索で上位表示される"から"AIに推薦される"への物差しの移行は既に始まっており、先に対応したサイトほど今後のAI経由流入で優位に立てる。

---

## 1. Lighthouseに「Agentic Browsing」カテゴリが登場

Chrome for Developersは2026年6月22日、サイトをAIエージェント対応にするための開発者向けツールキットを公開し、サイト診断ツール「Lighthouse」にAgentic Browsing(エージェントによる閲覧)という新カテゴリが加わったことを明らかにした。Chrome 150以降で利用可能で、ARIA構造の整合性やCumulative Layout Shift(レイアウトのずれ)、そしてサイトがWebMCP(ブラウザ標準で検討中のエージェント向けツール呼び出し仕様)やllms.txtに対応しているかをまとめて点検できる。

公式ドキュメントが明記する通り、現時点では他カテゴリのような加重平均の0〜100点スコアは存在せず、「合格したチェック項目の割合」を示す情報提供段階にとどまる。"エージェントWebの基準はまだ確立されていない"というのがGoogle自身の立場だ。

## 2. 実際に動かすと見えてくる「採点のクセ」

Classmethodのエンジニアが2026年11月、Claude Codeから「chrome-devtools-mcp」のLighthouse監査ツールを呼び出し、Chrome Developers公式ブログ自身のページを検証した結果が興味深い。Agentic Browsingの得点は43点(非公式の目安値)にとどまり、6つの監査項目のうちスコアに効くのは実質「agent-accessibility-tree(ARIAの整合性)」と「cumulative-layout-shift」の2項目だけだったという。WebMCPやllms.txt関連の項目は、そもそも実装していないサイトでは採点対象にすらならない。つまり現状は「エージェント対応の有無」よりも「既存のアクセシビリティ品質」がスコアを左右する段階にある。

## 3. Cloudflareも同時に「推薦される」ための指標を用意

Cloudflareも同時期にダッシュボードへ「Agent Readiness」を統合し、新たに「AEO(Answer Engine Optimization)」の診断を追加した。Diagnosticsタブは「エージェントがサイトを読み取れるか」という技術面を、AEOタブは「顧客がAIアシスタントに質問したとき、自社が競合より推薦されるか」という露出面を可視化する。@ITの報道によれば、改善提案にはCloudflareの設定画面へ直接遷移できる項目と、コーディングエージェント向けにコピーして使えるプロンプトの両方が付属する。

ただしCloudflare Radarの調査は厳しい現実も示す。robots.txtを設置するサイトは全体の78%とほぼ普遍的だが、その大半は従来の検索クローラー向けの記述であり、AIエージェント向けのMarkdownコンテンツ配信に対応するサイトはわずか**3.9%**。「クローラーは拒んでいないが、エージェントが実際に使える形にはなっていない」サイトが大多数という状況だ。

## 4. WebMCP自体はまだ実験段階

評価基準の土台となるWebMCPは、Chrome 149でOrigin Trial(試験公開)が始まったばかりの新仕様で、Chromeチームが2026年9月に出した利用枠拡大の申請では、ページ読み込みに占める登録率はまだ約0.51%にとどまると報告されている。基準そのものが固まりきっていない段階だからこそ、今から構造を整えておく先行者優位が働きやすい。

## Highliteへの示唆

1. **「エージェント対応診断」を新しい提案メニューにする** ― Lighthouse Agentic BrowsingとCloudflare Agent Readiness/AEOは無料で実行でき、結果は具体的な改善プロンプト付きで出力される。中小企業の多くはこの存在すら知らないため、診断結果を見せるだけで"自社サイトが未対応だった"という気づきを生みやすく、提案の入口になる。
2. **ARIA構造とレイアウト安定性は"AI対応"より先に効く既存課題** ― Classmethodの検証が示す通り、現状のスコアを左右するのは目新しいWebMCP対応ではなく、アクセシビリティとCLSという基本品質。Highliteが普段から提供している設計品質そのものが、そのまま"エージェント対応"のアピール材料になる。
3. **自社のrobots.txt運用を今のうちに見直す** ― 社内運用ドキュメントが指摘する通り、brandri.jp・highlite.co.jpは現在クローラーを全拒否する設定のままで、この分野のSEO/AEO効果はゼロの状態にある。顧客に"エージェント対応"を提案する立場として、自社サイトの是正(t29)を優先的に片付けておく必要がある。
