<div align="center">

# Sakurakun999

**Student Engineer / Web Developer & Data Analytics**

「誰でも迷わない・見やすい設計」と「統計とシンプルな可視化」を軸に、<br/>
オープンデータ分析基盤、教育カリキュラム可視化、実用PWA、開発者向けユーティリティを開発しています。

<br/>

[![Portfolio Website](https://img.shields.io/badge/Portfolio_Website-skrk999.com-1D4ED8?style=for-the-badge&labelColor=0F172A)](https://skrk999.com/)
[![GitHub](https://img.shields.io/badge/GitHub-@sakurakun999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sakurakun999)
[![Qiita](https://img.shields.io/badge/Qiita-@sakurakun999-55C500?style=for-the-badge&logo=qiita&logoColor=white)](https://qiita.com/sakurakun999)

<br/>

> **すべての制作物・詳細なプロフィールは公式ポートフォリオサイトで公開しています**  
> **[skrk999.com](https://skrk999.com/)** / **[制作物アーカイブ (skrk999.com/works)](https://skrk999.com/works)**

</div>

<br/>

---

### Core Philosophy / 開発指針

<table>
<tr>
<td width="33%" valign="top">

#### 01 / UI & UX
**誰でも迷わない・見やすい設計**  
デザインより見やすさ・わかりやすさを最優先に、デジタル庁デザインシステム（DADS v2）やWCAG AA準拠のアクセシビリティを取り入れた情報設計を行います。

</td>
<td width="33%" valign="top">

#### 02 / DATA & STATS
**統計とシンプルな可視化**  
行政・気象・教育・国会会議録などのオープンデータを構造化し、誰もが直感的に傾向を把握・解析できる可視化環境を構築します。

</td>
<td width="33%" valign="top">

#### 03 / SPEED & RELIABILITY
**実用性と表示速度の追求**  
Cloudflare Workers / R2 のエッジ実行や Service Worker によるオフライン対応（PWA）など、実環境での快適性と信頼性を追求します。

</td>
</tr>
</table>

<br/>

---

### Featured Projects / 代表的な制作物

| プロジェクト | 概要 | 主な技術 | リンク |
| :--- | :--- | :--- | :---: |
| **学習指導要領 小中一貫カリキュラム分析基盤** | 文科省学習指導要領の単元依存関係・教科横断連携（全280件）を原文引用・頁番号付きで可視化・分析 | `React 19` `TypeScript` `Cloudflare Workers` | [Web](https://education-flow.skrk999.com) |
| **気象庁 報道発表アーカイブ (非公式)** | 2000年以降の気象庁公式発表を全件アーカイブ。DADS v2準拠UIによる高速全文検索・PDFプレビュー | `React 19` `Cloudflare Workers` `R2` `DADS v2` | [Web](https://jma-press-archive.skrk999.com) |
| **福知山市 統計ダッシュボード** | 人口動態・気象・産業・財政などの自治体オープンデータを多角可視化＆カスタムCSV出力 | `React` `Chart.js` `Cloudflare Workers` | [Web](https://fukuchiyama-statistics-dashboard.skrk999.com) |
| **国会発言キーワード トレンド** | 国会会議録APIを用いた発言出現推移の年次比較・発言抜粋ドリルダウン・CSV出力ツール | `React 19` `TypeScript` `Cloudflare Workers` | [Web](https://diet-speech-trend.skrk999.com) |
| **ChronoGrid** | 特別時程・オフラインキャッシュ・WCAG AA対応のリアルタイム授業時間割配信PWA | `React 19` `Supabase` `Cloudflare Workers` `PWA` | [Web](https://chronogrid.skrk999.com) |
| **いろあわせ** | 個別ロック・WCAGコントラスト検証・色覚シミュレーションを備えた色彩設計ユーティリティ | `React 19` `TypeScript` `Tailwind CSS` `colord` | [Web](https://iroawase.skrk999.com) |
| **Sakurakun999のミニツール** | 文字数・UUID/ULID・QR・差分比較・サブネット計算など全13種の完全ローカル動作Webツール集 | `React 19` `TypeScript` `Cloudflare Workers` | [Web](https://tools.skrk999.com) |
| **Stub Portal** | 検証用スタブ・単体Webツール・実験的プロトタイプを集約・公開するポータルサイト | `React 19` `TypeScript` `Cloudflare Workers` | [Web](https://stub.skrk999.com) |

#### Open Source / 公開リポジトリ

| リポジトリ | 概要 | 主な技術 | リンク |
| :--- | :--- | :--- | :---: |
| **OpenTimetable** | オープンソースのリアルタイム授業時間割配信・管理システム | `TypeScript` `React` `PWA` | [Repo](https://github.com/sakurakun999/OpenTimetable) |
| **tegaki-ai-font-studio** | iPad（Apple Pencil）手書きスタジオ＋AI（FontDiffuser）漢字生成＆TTF/WOFF2フォントビルダー | `Python` `FontDiffuser` `FontTools` | [Repo](https://github.com/sakurakun999/tegaki-ai-font-studio) |

<p align="right">
  <em>その他の制作物（全17件以上）は <a href="https://skrk999.com/works"><strong>skrk999.com/works</strong></a> にて公開中</em>
</p>

<br/>

---

### Tech Stack / 技術スタック

<div align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,react,vite,html,css,tailwind,supabase,cloudflare,python,r,rust,github&perline=13&theme=dark" alt="Tech Stack Icons" />
</div>

<br/>

- **Languages**: TypeScript, JavaScript (ES6+), R, Python, Rust, HTML5, CSS3
- **Frontend / UI**: React 19, Vite, React Router, Tailwind CSS, Radix UI, Open Props, Pico.css, PWA (Service Worker), Web Audio API
- **Edge / Infrastructure**: Cloudflare Workers, Cloudflare R2, Cloudflare Pages, Supabase, GitHub Pages, WebMCP Bridge
- **Data / Design / Docs**: Chart.js, Plotly.js, DADS v2 (デジタル庁デザインシステム), 統計データ解析 (R), LaTeX

<br/>

---

<div align="center">

### Connect

[![Portfolio](https://img.shields.io/badge/skrk999.com-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://skrk999.com/)
[![GitHub](https://img.shields.io/badge/GitHub-sakurakun999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sakurakun999)
[![Qiita](https://img.shields.io/badge/Qiita-sakurakun999-55C500?style=for-the-badge&logo=qiita&logoColor=white)](https://qiita.com/sakurakun999)

<br/>

<sub>© Sakurakun999 | Built with precision and care.</sub>

</div>
