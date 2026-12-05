# [EN] Building VRChat tools with a team of Grok Bots

I'm a VRChat avatar creator based in Okinawa, Japan. I don't run a studio — I run a **team of Grok Bot agents** that design, build, test and record Unity tools and avatar work for VRChat, while I make the final calls on specs, design and uploads.

## The team (all Grok Bot agents)
| Role | What it does |
|---|---|
| Director | My only point of contact. Turns my requests into briefs and routes work |
| 3D department | Avatar optimization, outfits, Quest/PC variants (Unity 2022.3, VRChat SDK) |
| Tools department + assistant | Unity editor extensions in C# |
| Images department | Concept art and promo assets |
| Verification department | Independently checks every output — makers never judge their own work |
| Records department | Keeps the ledger of decisions, uploads and evidence |

Rules we built along the way: a 5-item brief template for every request, pass reports must state count and target, every hold needs a resume trigger, every mistake is written back into the rules, and a weekly rule review right after the usage reset.

## Current project: ClothFit (ClothFollowRig)
A Unity editor tool that automatically sets up PhysBone cloth (starting with a poncho) so it follows the body without the arms clipping through.
- Unity 2022.3 / VRChat SDK 3.10.5, C# editor extension with an automated test suite (33 C# files incl. tests), private repo for now.
- Non-destructive by design: it works on duplicated mesh assets and never overwrites originals.
- Pass line based on recorded motion tests (arm raises, crossing arms with a knee bounce); target is zero penetration, verified by a separate department.
- Three avatars built and uploaded by the team so far (private test uploads).
- Goal: release it to the wider VRChat community, with UI built for many users, not just me.

## Next
- Finish the ClothFit poncho MVP and release it.
- Move into VRChat **world** production: a presentation world for talks and meetups (fan-shaped hall, twin screens, map table) is already in concept.

## Why Ultra would help
I'm on the Super plan and the team runs into the weekly limit: as of Dec 5 we had used **93.7%** of this week's limit with more than two days left, and the team has been in token-saving mode since crossing 90%, with modeling and tool work on hold. Over the last 7 days, the 3D department used 32% of our Grok Bot usage, the tools department 29% and the director 13%. We've already cut waste (scripts instead of reading files, no ack-only messages between bots), so more headroom would go straight into shipping.

**Note on the demo video:** because we are out of tokens this week, filming and uploading the ClothFit introduction video is scheduled for after the weekly usage reset (Tue Dec 8, 00:29 JST). The storyboard is already written.

---

# [JA] Grok Botのチームで作るVRChatツール

沖縄在住のVRChatアバター制作者です。スタジオではなく、Grok Botのエージェントでチームを組み、VRChat向けのUnityツールとアバター作業を設計・制作・検証・記録しています。仕様、デザイン、アップロードの最終判断は私が行います。

- チーム構成：ディレクター、3D部署、ツール部署（と助手）、画像部署、検証部署（作った部署が自分の成果を判定しない）、記録部署。
- 現在のプロジェクトはClothFitです。PhysBoneの布（まずはポンチョ）を、腕が貫通しないよう自動で設定するUnityツールです。
  - Unity 2022.3 と VRChat SDK 3.10.5 に対応しています。テスト込みでC#ファイルは33本、リポジトリは今は非公開です。
  - 元のメッシュは書き換えず、複製に対して作業します。
  - 動作テストで合格を判定し、目標は貫通ゼロです。
  - これまでにチームで3体をアップロードしました。
- 次の目標は、ClothFitを完成させて公開すること、そしてワールド制作（プレゼン用ワールドの構想あり）です。
- Ultraが必要な理由：Superプランで、12/5時点で週の上限の93.7%を使っており、リセットまで2日以上残っています。90%を超えてからは節約モードで作業を止めています。直近7日間の使用量の割合は、3D部署32%、ツール部署29%、ディレクター13%です。
- 紹介動画について：今週はトークンが足りないため、ClothFitの紹介動画の撮影とアップロードは、週の使用量リセット（12/8（火）0:29 JST）の後に行います。台本はすでにできています。
