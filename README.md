# 吉本 覇人 / Yoshimoto Haruto

**HAL名古屋 IT学部 高度情報学科 在学中 — 2028年3月卒業予定**

「どう作るか」より先に、「なぜそう作るか」を決める。
体験から逆算して実装を選ぶ、Webエンジニアです。

---

## 大事にしていること

初音ミク「マジカルミライ 2026」プログラミング・コンテストへの応募作品では、あえて**スコアや判定を置かない**設計を選びました。評価や失敗でユーザーを急かすのではなく、触れるほど世界が育つ正のフィードバックに体験を統一するためです。

ゲージや到達度といった内部状態も**画面に数値としては出さず**、風の量・灯りの強さ・水面の反射といった見た目の変化だけで伝わるようにしました。

こうした「体験から逆算して実装を選ぶ」進め方で、ものづくりに取り組んでいます。

---

## 使用技術

**中心的に使っている技術**

`TypeScript` `Next.js` `React` `PixiJS` `Vite` `Tailwind CSS` `shadcn/ui`

**使用経験のある技術**

`Supabase` `Python` `FastAPI` `TextAlive App API` `Zustand` `Konva` `Ollama` `Playwright` `HTML / CSS` `jQuery` `Java` `Git / GitHub`

---

## 制作実績

### 空と灯りのソナーレ

> 初音ミク「マジカルミライ 2026」プログラミング・コンテスト 応募作品

歌詞の風で凧を揚げ、歌詞の灯りで祭りをともす — 昼と夜、ふたつの「湖のソナーレ」。

コンテストのテーマ「湖のソナーレ」と、開催地・浜松の浜松まつり（凧揚げ・御殿屋台）を掛け合わせたWebリリックアプリです。TextAlive App API による歌詞同期の上に、スコアや判定のない「駆け引き」型のゲーム性を載せ、歌詞に触れるたびに世界が応える手触りを目指しました。課題曲6曲すべてに対応しています。

| こだわった点 | 内容 |
| --- | --- |
| 音ゲーにしない設計 | スコア・コンボ・判定・ゲームオーバーを一切置かず、触れるほど世界が育つ正のフィードバックに統一 |
| 数値を見せずに状態を伝える | ゲージや高度を数字で表示せず、風の量・凧糸の発光・提灯の明るさ・水面反射の強さだけで表現 |
| 画像素材に頼らず全描画 | 空・湖・石畳・波紋・凧・御殿屋台・提灯、初音ミクの影絵まで PixiJS 8 でコード描画 |

**使用技術**： TypeScript / PixiJS 8 / Vite+ / TextAlive App API

🔗 [デモを触ってみる](https://majicalmirai-2026.vercel.app) ・ [リポジトリ](https://github.com/haru-yoshi-5/majicalmirai-2026)

---

### 個人開発

| 作品 | 状態 | 概要 | 使用技術 |
| --- | --- | --- | --- |
| **[NextScope](https://nextscope.vercel.app)** | 公開中 | Next.js の動きを実際に確認しながら学べる Web 教材。Server Components や Server Actions の処理フローを可視化する。教材ページ自体が解説している技術で動き、21本の教材を公開中 ・ [リポジトリ](https://github.com/haru-yoshi-5/Next.js) | Next.js 16 / React 19 / TypeScript / shadcn/ui / Shiki |
| **[KOEBIT](https://github.com/haru-yoshi-5/OpenUTAU)** | 開発中 | 歌声合成ソフト OpenUtau の調声作業を支援する Web アプリ。USTX をブラウザで読み込み、ピッチ編集や調声プリセットを試して書き戻せる。ローカル AI（Ollama）による調声提案にも対応 | React 19 / TypeScript / Konva / Zustand / Ollama / Vite+ |
| **ai-food-manage** | 制作中 | 食材の管理を AI で支援する Web アプリ。フロントからバックエンド、AI 機能までを一通り自分で組み立てる | Next.js / Supabase / FastAPI / Python |
| **BotなしAI会議改善アプリ** | 制作中 | Bot を会議に参加させず、録音や音声ファイルから AI が議事録を生成し会議の無駄を分析する | Next.js / TypeScript / shadcn/ui |

### 学内コンテスト作品

学内コンテストや、外部コンテストの学内審査に出した作品です。

| 作品 | 時期・結果 | 概要 | 使用技術 |
| --- | --- | --- | --- |
| **[まなびのわ](https://github.com/user-fm/manabinowa)** | 🏆 HAL名古屋 学内3校合同コンテスト 技術力賞 | U-22プログラミング・コンテスト応募作品。全国のボランティアや地域住民の力を借りて、公立小中学校の教員の校務負担を減らす Web サービス。4人のチームで開発し、ボランティアのマッチング・オンライン指導のセッションルーム・AI によるチャット監視の実装を担当 | Next.js 16 / React 19 / TypeScript / Supabase / Drizzle ORM / Zod |
| **[アーティストサイト](https://github.com/haru-yoshi-5/HAL-WF11-ArtistSite)** | 🏆 1年前期 構成力賞 | 「25時、ナイトコードで。」を題材にした、アーティスト公式サイト風の5ページ構成のサイト | HTML / CSS |
| **[スポーツ系サイト](https://github.com/haru-yoshi-5/HAL-WF12-SportsSite)** | 🏆 1年後期 銀賞 | フィットネスジムを題材にした1ページ完結のサービスサイト。スライダーやスクロール演出を実装 | HTML / CSS / JavaScript / jQuery |

---

## 連絡先

- **ポートフォリオ** — https://haru-yoshi-5.github.io/
- **メール** — harutoyoshimoto2@gmail.com

お気軽にご連絡ください。
