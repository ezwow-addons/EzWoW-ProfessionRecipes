<!--
CurseForge summary (EN): A recipe book for all 12 professions with reagents, skill and where to learn, unlearned-profession tabs, reagent "used in" tooltips, recipe learned status across your characters and one-click disenchant / lockpick.
-->

# EzWoW - Profession Recipes

**English** · [한국어](#한국어)

A recipe book for WoW Forever: **12 professions and all their recipes** (camping recipes included) with reagents, skill levels and where to learn them. It adds **tabs for professions you have not learned** and a **missing-recipes tab** to the profession window, and `/ezpr` opens it on its own even if you know no profession.

![Recipe guide](https://raw.githubusercontent.com/ezwow-addons/EzWoW-ProfessionRecipes/master/docs/images/ui_en.png)

![Level up planner](https://raw.githubusercontent.com/ezwow-addons/EzWoW-ProfessionRecipes/master/docs/images/leveling_en.png)

![Settings window](https://raw.githubusercontent.com/ezwow-addons/EzWoW-ProfessionRecipes/master/docs/images/settings_en.png)

*In-game screenshots with the addon set to English. The game client is Korean, so game text such as zone, item and spell names stays Korean. Character and player names and chat text are blurred.*

## Features

### Recipe window
- Alchemy, Blacksmithing, Enchanting, Engineering, Leatherworking, Tailoring, Mining (smelting), Cooking, First Aid, Herbalism, Skinning and Fishing (camp gear).
- Search by recipe name (Korean or English), reagent, zone or ID; filters for favorites, profitable recipes, Forever-new recipes, recipes bought with a currency, recipes that need a reputation, skill 225 or less, other faction, all professions, hide learned, learnable now, hide recipes with no known source.
- Recipes whose learn source is not confirmed in the game yet are marked **(source unknown)**, and the leveling planner skips them.
- **Favorites**: click the star on a recipe to gather it at the top of the list.
- **Craft profit**: recipes that make money when you buy the reagents and sell the result at the auction house show the profit in green in the list; the details show profit or loss after the 5% cut.
- **Merchant's Favor**: favor recipes show the cheapest way to earn the favor (a waylaid crate from the auction house filled with its cheapest bundle), with the crates and cost needed.
- Required skill in difficulty colours; details with skill steps, amount made, where to learn (trainers, vendors per faction with coordinates and reputation, drops, quests) and reagents, plus recipe shops and drops EzWoW users saw in the game.
- Find vendors, trainers and quests on the map with EzWoW - Map Finder (button or right-click). With coordinates you get a waypoint and a direction arrow with the seller's name; recipes with no place get their source in chat.

### Level up (new)
- A **Level up** tab beside the profession window: what to make, and how many, from your skill to a target, picking at each skill the recipe with the lowest material cost per skill point, with where to train the next rank.
- One **shopping list** for the whole path at **auction house prices** (vendor price when lower), less what your bags and bank hold; bolts and other materials the profession makes for less are made instead.
- Click a step or **Next** to pick the recipe in the profession window with the count filled in.
- **Tools first**: a missing tool a step needs (an enchanting rod, a blacksmith hammer) gets a step that makes one, or goes on the shopping list.
- **One press, one craft**: the **Craft** button (or a key you choose for it, used only while the window is open) makes the current step: items all at once, enchants one at a time on the picked or cheapest bound item, with the next press confirming a replace of the same enchant.

### Tooltips
- **Reagents**: how many recipes use the item, per profession; hold Shift for the recipe names.
- **Recipe items**: Learned / Can learn (requires skill N) / Skill too low, plus your other characters who already know it, shown as first name and surname in class colour.
- **Craft cost**: items a recipe makes show what their reagents cost at auction prices (vendor price when lower) next to the item's own auction price, on every character, with or without the profession. Enchants show the cost of one craft on their spell tooltip and in the recipe details.
- The addon name is shown once, in small grey text, under the lines it adds.

### One-click item actions (default Alt)
- Hold the key and left-click a bag item to disenchant, pick a lock, use a skeleton key or unlocking scroll, decipher a Forever scroll or feed your pet.

## Working with other EzWoW addons
- **EzWoW - Tooltip**: when this addon shows the reagent and recipe-status lines, EzWoW - Tooltip leaves out its own matching lines, so nothing shows twice.
- **EzWoW - Map Finder**: needed for Find on Map.

## Gamepad
- With the gamepad UI on, EzWoW windows work with a gamepad: D-pad to move, A (✕) to press, X (□) for right-click, LB/RB to scroll, B (○) to close. A key guide in your pad's button style shows under the window.
- With no game window open, press **View (Back) / Create** to move to the EzWoW frames on screen. Press it again or B to go back.
- To use another button: Key Bindings > AddOns > EzWoW > "Gamepad: move to / leave the EzWoW frames" (with EzWoW-MapFinder installed).

## Record sharing
- Shared by all EzWoW addons and **on by default**: quest NPCs, rare monster sightings, item drops and gathering spots you have seen yourself are shared with other EzWoW users.
- `/ezshare on` / `off`, `/ezshare channel on` / `off`, `/ezshare status`

## Commands
- `/ezpr` (`/apr`, `/제조법`, `/전문기술`) — open the recipe window
- `/ezpr level` — Level up window
- `/ezpr config` — settings
- `/ezpr left|bottom|side` — tab position
- `/ezpr quick alt|ctrl|shift|off` — one-click action key
- `/ezpr lang auto|ko|en|de|fr|es|ru|cn|tw` — change the language
- `/ezpr reset` — reset settings (learned recipes saved per character are kept)

Languages: English, 한국어, Deutsch, Français, Español, Русский, 简体中文, 繁體中文.

---

## 한국어

WoW Forever용 제조법 도감입니다. **12개 전문 기술의 모든 제조법**(야영 제조법 포함)의 재료 · 필요 숙련도 · 배우는 곳을 보여 줍니다. 전문 기술 창 옆에 **배우지 않은 전문 기술 탭**과 **안 배운 제조법 탭**을 붙여 주고, 전문 기술이 하나도 없어도 `/ezpr`로 단독 창을 열 수 있습니다.

![제조법 도감](https://raw.githubusercontent.com/ezwow-addons/EzWoW-ProfessionRecipes/master/docs/images/ui_ko.png)

![올리기 계획](https://raw.githubusercontent.com/ezwow-addons/EzWoW-ProfessionRecipes/master/docs/images/leveling_ko.png)

![설정창](https://raw.githubusercontent.com/ezwow-addons/EzWoW-ProfessionRecipes/master/docs/images/settings_ko.png)

*실제 게임 화면입니다(WoW Forever, 한국어 클라이언트). 캐릭터 · 다른 플레이어 이름과 채팅 내용은 가렸습니다.*

## 기능

### 제조법 창
- 연금술 · 대장기술 · 마법부여 · 기계공학 · 가죽세공 · 재봉술 · 채광(제련) · 요리 · 응급치료 · 약초 채집 · 무두질 · 낚시(야영 설비).
- 한 · 영 제조법 이름, 재료, 지역, ID로 검색. 즐겨찾기만 · 이득 나는 것만 · 포에버 신규만 · 주화로 사는 것만 · 평판이 필요한 것만 · 숙련 225 이하 · 다른 진영 숨기기 · 모든 전문 기술 검색 · 배운 것 숨기기 · 지금 배울 수 있는 것만 · 획득처 모르는 제조법 숨기기 필터.
- 게임에서 배우는 곳이 아직 확인되지 않은 제조법은 **(획득처 미확인)**으로 표시하고, 올리기 계획에서 뺍니다.
- **즐겨찾기**: 제조법의 별을 누르면 목록 맨 위에 모입니다.
- **제작 이득**: 경매장에서 재료를 사서 만들어 팔면 남는 제조법은 목록에 이득이 초록색으로 나오고, 상세 정보에 수수료 5%를 뺀 이득·손해가 나옵니다.
- **상인의 호의**: 호의로 사는 도안에 가장 싸게 호의를 얻는 길(경매장의 잘못 놓인 보급품 + 가장 싼 물품 묶음)과 필요한 상자 수 · 비용을 보여 줍니다.
- 필요 숙련도를 난이도 색으로 표시하고, 숙련 단계 · 제작 수량 · 배우는 곳(전문가, 진영별 상인과 좌표 · 평판, 드랍, 퀘스트) · 재료를 자세히 보여 줍니다. EzWoW 사용자가 게임에서 확인한 도안 상점 · 드롭도 함께 나옵니다.
- EzWoW - Map Finder로 상인 · 전문가 · 퀘스트 위치를 지도에서 찾습니다(단추 또는 우클릭). 좌표가 있으면 웨이포인트와 방향 화살표(판매자 이름 표시)가 나오고, 위치가 없는 제조법은 채팅창에 획득처를 알려 줍니다.

### 전문 기술 올리기 (새 기능)
- 전문 기술 창 옆 **올리기** 탭: 지금 숙련도에서 목표까지 무엇을 몇 개 만들지, 숙련도마다 한 점 올리는 재료비가 가장 싼 제조법으로 보여 주고 다음 단계를 배울 때도 알려 줍니다.
- 경로 전체의 **장보기 목록**을 **경매장 시세**(상점가가 더 싸면 상점가)로 계산하고, 가방 · 은행에 있는 것은 뺍니다. 두루마리처럼 직접 만드는 편이 싼 재료는 만들기로 나옵니다.
- 단계나 **다음** 버튼을 누르면 전문 기술 창에서 그 제조법을 고르고 만들 개수를 채웁니다.
- **필요한 도구 먼저**: 단계에 필요한 도구(마법막대·대장장이 망치)가 없으면 하나 만드는 단계가 들어가거나 장보기 목록에 들어갑니다.
- **한 번 눌러 만들기**: **만들기** 버튼(또는 정해 둔 단축키, 창이 열려 있는 동안만)으로 지금 단계를 만듭니다. 물건은 한 번에, 마법부여는 고른 물건이나 귀속된 가장 싼 물건에 한 번씩 걸고, 같은 마법부여를 덮어쓰는 확인은 다음 누름이 '예'를 누릅니다.

### 툴팁
- **재료**: 그 재료를 쓰는 제조법 수를 전문 기술별로 표시하고, Shift를 누르면 제조법 이름 목록.
- **제조법 아이템**: 배움 / 배울 수 있음(숙련 N 필요) / 숙련 부족과, 이미 배운 내 다른 캐릭터를 "이름 성"(직업 색)으로 표시.
- **제작 비용**: 제조법으로 만드는 아이템에 재료를 경매장 시세(상점이 더 싸면 상점 가격)로 더한 값과 그 아이템의 경매장 가격을 함께 보여 줍니다. 전문 기술이 없는 캐릭터에도 보입니다. 마법부여는 주문 툴팁과 제조법 상세에 한 번 만드는 비용이 나옵니다.
- 이 애드온이 추가한 줄 아래에 애드온 이름을 작은 회색 글씨로 한 번만 표시합니다.

### 원클릭 아이템 실행 (기본 Alt)
- 키를 누른 채 가방 아이템을 좌클릭하면 마력 추출 · 자물쇠 따기 · 해골 열쇠 · 잠금 해제 두루마리 · 포에버 두루마리 해독 · 야수 먹이 주기를 바로 실행합니다.

## 다른 EzWoW 애드온과 함께 쓰기
- **EzWoW - Tooltip**: 이 애드온이 재료 · 제조법 상태 줄을 보여 주면 EzWoW - Tooltip은 같은 줄을 생략해 두 번 나오지 않습니다.
- **EzWoW - Map Finder**: 지도에서 찾기에 필요합니다.

## 게임패드
- 게임패드 UI를 켜면 EzWoW 창을 패드로 다룰 수 있습니다. 방향키로 이동, A(✕)로 누르기, X(□)로 오른쪽 클릭, LB/RB로 스크롤, B(○)로 닫기입니다. 창 아래에 연결된 패드 모양으로 키 안내가 나옵니다.
- 블리자드 창이 열려 있지 않을 때 **보기(Back) / Create 버튼**을 누르면 화면의 EzWoW 프레임으로 이동합니다. 다시 누르거나 B를 누르면 돌아갑니다.
- 다른 버튼을 쓰려면: 설정 > 단축키 > 애드온 > EzWoW > "게임패드: EzWoW 창으로 이동/돌아가기" (EzWoW-MapFinder 설치 시)

## 기록 공유
- 모든 EzWoW 애드온이 함께 쓰며 **기본으로 켜져 있습니다**. 직접 확인한 퀘스트 NPC, 희귀 몬스터 목격, 아이템 드롭, 채집 위치를 다른 EzWoW 사용자와 나눕니다.
- `/ezshare on` / `off` (또는 `/공유`), `/ezshare channel on` / `off`, `/ezshare status`

## 명령어
- `/ezpr` (`/apr`, `/제조법`, `/전문기술`) — 제조법 창 열기
- `/ezpr level` (`올리기`) — 전문 기술 올리기 창
- `/ezpr config` (`설정`) — 설정창
- `/ezpr left|bottom|side` — 탭 부착 위치
- `/ezpr quick alt|ctrl|shift|off` — 빠른 실행 키
- `/ezpr lang auto|ko|en|de|fr|es|ru|cn|tw` — 언어 변경
- `/ezpr reset` — 설정 초기화(캐릭터별 배운 제조법 기록은 유지)

지원 언어: English, 한국어, Deutsch, Français, Español, Русский, 简体中文, 繁體中文.

---

**Support:** If you find this addon useful, you can support its development. [Buy Me a Coffee ☕](https://buymeacoffee.com/qqhrqqhr2)

**후원:** 애드온이 도움이 되셨다면 개발 후원으로 응원해 주세요. [Buy Me a Coffee ☕](https://buymeacoffee.com/qqhrqqhr2)
