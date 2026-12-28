# ContrastAtlas Studio — v1.0.0 正式配布版

[正式ZIPを入手](ContrastAtlasStudio-v1.0.0.zip) · [SHA-256](ContrastAtlasStudio-v1.0.0.zip.sha256)

[English](README.en.md) · [MIT](LICENSE)

**配色を一つ変えたとき、どのモード・用途・保護役割に影響するかを説明できるデザイン作業台。** UI制作者が明色・暗色などを管理すると、primitiveがaliasを介して複数の用途に波及します。色対単体の確認では依存先に低い比や保護色の変化が残る場合があります。ContrastAtlasはモード別色トークン、宣言用途ペア、保護色、有限候補の最小変更、版差分、レビュー、検証可能なCSSとJSON引渡しを繋ぎます。

**正式配布版 v1.0.0。実ブラウザ受入ゲート合格。** 開発ZIPの同一実装・同一試験コードで [公式無料標準GitHub Actions](https://github.com/Masanori-Spec/contrast-atlas-studio/actions/runs/52296068345)（commit 052cf79eed654ab7a593bacb6d5b8c6ad7a3a99f、job 161731074455）を実行・成功確認しました。正式版は版情報・文書・証跡・配布ZIP選択workflowのみ変更し、実装・試験・検証ツールはバイト同一。正式ZIP名での公開後CIは再実行が必要（未実行）。スクリーンショット目視、物理端末、他ブラウザ、スクリーンリーダー手動検証は未実施です。

## 起動

Python 3.10以上と一般ブラウザ。Node.js 20以上は開発テスト用。実行時依存パッケージ、アカウント、APIキー、外部素材/通信なし。

    python3 tools/serve.py

http://127.0.0.1:8767/ を開きます。file://直開きは対象外。日本語初期表示、English切替。ブラウザの同一プロファイル/originで保存し、完全バックアップを別に保管してください。

## 合成デモ：Prism UI

完全自作の抽象UI配色、明色/暗色2モード、12トークン、24色割当、10宣言用途。初期は数値PASS6、FAIL4。実在アプリの色、個人情報、秘密情報は含みません。

1. **概要**で置換確認し合成デモを読み込む。
2. **モード・トークン**で muted、accent 等のliteral色と caption-text / border / button-bg のalias経路を確認。追加モードは全色を明示割当、missing/cycleは保留。
3. **用途ペア・保護**で文字・背景等の宣言ペアと指定比を確認。明色caption、border、button、暗色captionが未達。focusは色を解決した値で2モード保護。SVG不透明色対とその外側の数値/コードを表示する（見本の不合格色をアクセシビリティ適合とはみなさない）。
4. **候補修復計画**で72候補を探索。8組が全10チェック・2保護を満たし、変更割当数→RGBコード差絶対値合計→候補列辞書順の有限優先順位で最良案を提示。暗色muted #9BA5B8、明色accent #575AC6、明色muted #707070 の3変更、コード差406。明・暗focus保護維持。確認・理由入力して計画を再計算し適用する。
5. **版の影響比較**：直接色変更3割当、間接alias解決5割当、用途証跡変更5、FAIL解消4。
6. **レビュー・配布**で全10数値PASSを確認し作者レビュー理由を入力。すべて現hashでレビュー済、未解決トークン0、保護違反0でレビュー済みpacket/CSSを保存。個別と一括レビューは表示フィルター範囲だけに限定されない。レビュー前・矛盾時は診断packetのみ。
7. **保存・復旧**で監査・完全バックアップ、直前保存への復元。検証ボタンは受取packetと過去適用計画を完全再構築する。

## 技術的工夫

- 不透明RGB8（#RRGGBB）と同モードalias（@token）のみ。全モード値を明示し、知らないaliasやcycleは経路付き保留。未使用tokenの未解決も配布不可。一般のDTCG、CSS式、透明色等は対象外。
- sRGB相対輝度を有理数・BigInt整数5乗比較で厳密上下界（S=10^18）にする。比の上下界と千分率閾値を整数交差積で比較し、下限が必要値以上だけPASS、上限が未満ならFAIL、それ以外UNCERTAIN/HOLD。表示6桁も安全側に切下/切上。#777777対白は4.5未達、#767676は通過。丸めてPASSにしない。独立PythonはNewton整数根と証明不等式・高精度Decimalで確認。一般的なWCAG評価ではなく宣言色対の数値判定。
- 有限修復：literal割当のみ、作者が列挙した色と元色を選択肢にする。alias終端依存を事前計算し全指定ペアと保護色を評価。独立Pythonは各候補の全グラフを再解決。組合せ/作業上限、未知alias、適合候補なしならHOLD。コード差は知覚的色差や無制限の最適化ではない。
- 明示適用前に計画を世界SHA・候補から再構築。一回ごとの適用前世界、完全計画、適用後hash、理由を保持。packet作成時に現在の計画と過去の有限最適案も再計算。整合するhashごと書き換えても独立再構築が一致しなければ拒否。
- 用途のhashは宣言、alias経路、解決色、比区間に結合。変更で古いレビューを検出。基準版と現在を別計算、直接割当変更と間接解決差を分離。
- 完全JSON：世界、基準版、全役割/用途、保護、レビュー、監査、候補/適用済計画、SHA manifestを含む。レビュー済み時のみ theme.css に明示 data-contrast-mode セレクタ内の --ca-<token> 変数を出力。任意のCSS/実UIを生成・判定しない。
- 一つのIndexedDB readwriteでcurrent/previous snapshot。別タブが先に保存したら自動上書きせず未保存バックアップと再読込。版復元は現レビュー解除、監査/適用履歴保持。日英7画面、局所表スクロール、キーボード/ラベル、厳格CSP、SVG属性で色見本。入力をHTMLとして解釈しない。

## 合格済み検証実績（開発ZIPと同一の実装・試験）

- Node 22 tests PASS：256channel証明、白黒/同一/境界色、alias cycle/missing、有限候補と保護、予算拒否、stale/歴史証跡改変、配布gate、全7画面×2言語×3状態の仮想DOMラベル/SVG、バックアップ。
- 独立Python：26合成packet・260用途記録（診断19、レビュー済7）、256channel上下界、1000色対区間、高精度Decimalによる実比区間内確認。4096組合せも各候補全aliasを再解決し独立一致。変更CSSのSHA/manifestを同時に書き換えても拒否。
- 合成4096候補（Node、実ブラウザではない）：6独立slot×4選択肢、64 feasible、変更6、RGBコード差1044、6レビュー済。1回の実測探索47ms、再検証適用+レビュー59ms、packet46ms、21,536B。端末/グラフにより変動。
- HTTP15 exact bytes/CSP/Referrer/DNS/Content-Type PASS。実Chromium 151.0.7922.34（検証済開発ZIP）で10チェック合格。構造化色編集、実SVG computed fill、保護HOLD、72候補/8実現可能/3変更/distance406、実CSSダウンロードを独立ローカルHTMLで消費（6要素10 computed属性・670B）、歴史receiptとPython独立再構築、基準/previous/独立context、実2タブ競合、56 responsive（4幅×2言語×7画面）、14 accessible-name views、表スクロールキーボード操作、4096実browser oracle（64 feasible/6変更/distance1044/6レビュー、89/85/99ms、21,536B）、外部試行/送信・ページエラー0。時間は機器・入力に依存。実測証跡 (ZIP: ContrastAtlasStudio/docs/evidence/browser-e2e-verified.json)・受入ゲート (ZIP: ContrastAtlasStudio/docs/CI-BROWSER-GATE.md)。

再現：

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/demo-diagnostic.json
    python3 tools/verify_packet.py examples/demo-reviewed.json
    python3 tools/check_http.py
    node --input-type=module -e 'import {performanceExperiment} from "./tests/browser-perf.js";console.log(JSON.stringify(await performanceExperiment()))'

導入済み公式Chromiumで実ブラウザ受入：

    CONTRASTATLAS_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/contrastatlas-browser

[公式無料標準CI](.github/workflows/browser-ci.yml)は公開repoのみ、ubuntu-24.04、contents:read、20分timeout、cache/成果物アップロード/有料runnerなし。公式Playwright1.62.0とChromium、exact formal ZIP sidecar SHA・全manifest・root/同梱workflow一致で選択試験。

## 対応外・制限

合成の不透明8bit sRGB色対・名前付きモードのみ。写真、透明、勾配、合成、色管理、HDR、他色空間、影、画像文字、実フォント/AA、色覚、動的UI/任意CSS、実サイト、DTCG準拠、WCAG/法令適合性を判定しません。作者が適切な前景/背景、対象用途・状態と閾値を宣言してください。需要・WTP・特定ツール統合未検証。見本は実アプリではなく色対です。

モード6、token96、用途240、保護576、候補8slot/各8色＋元色、組合せ5000、作業上限2,000,000、適用履歴10・累積探索作業4,000,000、監査10000、backup20MiB/packet40MiB。上限超過や不明は保留、部分結果を合格にしない。見本先頭24、表先頭100でも全packetに保持。任意の悪意あるファイルのセキュリティ検査製品ではありません。入力は非機密・合成UI色のみ。原本とレビュー理由を保持するのでbackup/packetは情報除去でも暗号化でもなく、SHAは真正性の署名ではありません。

厳密数学・設計 (ZIP: ContrastAtlasStudio/docs/ARCHITECTURE.md) · 一次資料と既存作差 (ZIP: ContrastAtlasStudio/docs/PRIMARY-SOURCES.md) · 診断例 (ZIP: ContrastAtlasStudio/examples/demo-diagnostic.json) · レビュー済例 (ZIP: ContrastAtlasStudio/examples/demo-reviewed.json)
