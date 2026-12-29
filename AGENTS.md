# エージェント向けの作業指針

## 言語とコミット

- 開発者向けの文書（このファイル、設計思想、要件、ADR など）は日本語で書く。
    原則として英語版との二重管理はしない。コードコメントは英語で書く。
- コミットメッセージは英語で [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) に従う。
    種別には `feat`、`fix`、`refactor`、`perf`、`docs`、`test`、`build`、`chore` を使う。スコープは任意。
- 簡潔な件名の後に空行を入れ、何をなぜ変更したか、保守する人にとって重要な代償や影響を本文で詳しく説明する。

## 設計判断

設計判断の前に、[設計思想](docs/philosophy.md)にある目的と価値観、関係する[要件](docs/requirements.md)、
該当する承認済みの [ADR](docs/adr/) を読む。各文書の状態を確認し、草案を承認済みの決定として扱わない。

機能の目的、技術的な事実、プロジェクトの価値観と要求に照らして選択肢を比較する。

次の場合は、判断する前に作業を止めてユーザーに確認する。

- ADR や合意済みの原則・方針など、承認済みの決定を変更・撤回する、または例外を設ける場合。
    実装に合わせて文書を変更する場合も含む。
- 依頼された修正方法によって、利用者に見える挙動が新たに生じたり、
    通信量やメモリ使用量の増加、新たな制限などの代償が生じたりする場合。
- 複数の選択肢が残り、目的だけではどれを選ぶか決まらない場合。

「全部直して」のような広範な依頼は、設計判断の委任を意味しない。

### 試行中：依頼の範囲を超える改善

依頼と既存の合意を満たすのに不要な改善は実装せず、その承認を得るためだけの質問もしない。
必要な確認は行い、上記の条件に該当する場合はユーザーに尋ねる。現状を承認の根拠にしない。

## アーキテクチャ決定記録（ADR）

### 実装の前後

- 変更を実装する前に、`docs/adr/` から関係する ADR を読む。守るべき決定と、その決定に至った機能の目的を把握する。
    コードの構成と最適化は [ADR 0001](docs/adr/0001-keep-effects-local.md)、
    読みやすさは [ADR 0002](docs/adr/0002-explain-the-problem-and-its-solution.md) を参照する。
- 実装と承認済みの決定が両立しない場合は作業を止める。何がなぜ両立しないのかを説明し、ユーザーに確認する。
    解決のために ADR を書き換えてはならない。
- 実装後は、変更した機能が決定に従い、かつ本来の目的を引き続き果たしていることを確かめる。

### ADR の書き方

プロジェクトの価値観、要求、承認済みの決定からは導けない判断がある場合に限り、ADR を書く。

元の議論を知らないエージェントが、当時と同じ根拠で承認された判断にたどり着けるように書く。

承認を提案する前に、その ADR によって読者が何を判断できるようになるのかを実例で示す。
採用案と他のもっともらしい案との違いが出る具体例を使う。
ユーザーが決めていない状況にまで決定の適用範囲が広がっていないことを確かめる。

`docs/adr/` に一つの決定につき一つのファイルを置く。将来の読者に判断の根拠が伝わるようにする。

- 表題：番号と、何を決めたか。
- `Status` と `Date`：承認の状態と日付。
- 背景：機能の目的、重視する価値観、判断が必要になった理由。
- 決定：何を選び、なぜそうしたか。
- 結果と代償：得られる利点と、引き換えに受け入れた制約やコスト。

実装ファイルの一覧、進捗報告、現在の実装状況の説明は含めない。

### 承認と変更

- 実装後に ADR を書く場合でも、ユーザーが承認した決定だけを `accepted` と記録する。
    既存のコード、テストの合格、エージェントの解釈は承認の根拠にならない。
- 承認済みの決定を変更・撤回したり、例外を設けたりする場合は、実施する前にユーザーの承認を得る。
    何をどう変更するかを新しい ADR に記録する。
- 承認済みの ADR を書き換えてはならない。ユーザーが後継の ADR を承認した場合に限り、
    旧 ADR の `Status` を `superseded` に変更し、そこに後継へのリンクを追加してよい。他の部分はそのまま残す。

## リポジトリの構成

- これは Garry's Mod アドオンであり、一般的なアプリ・ライブラリのビルドではない。
    実行時のエントリポイントは `lua/autorun/splashsweps_includes.lua`。
- モジュールファイルは、利用する各ファイルの先頭で `ss.import "<path under lua/ without .lua>"` により読み込まれる。
    `autorun.lua` では読み込まれない。
    `lua/splashsweps/shared/import.lua` を参照。
- `lua/autorun/splashsweps_includes.lua` は、`splashsweps/shared/`
    および `splashsweps/client/` の下にあるすべての Lua ファイル（サブディレクトリを含む）をクライアントに送信する。

## 主なファイルと処理の流れ

- `lua/weapons/weapon_splashsweps_test.lua` は、ゲーム内で手早く動作確認するのに最適なファイルだ。
    スポーン可能な武器 `Inkling base` を定義している。
- サーバーと各クライアントは、それぞれの `autorun.lua`
    から `CacheBuilder.Load`（`lua/splashsweps/shared/mapcache/cachebuilder.lua`）を通じてマップキャッシュを読み込む。
    各マシンは、`data/splashsweps/<map>.dat` が存在しないか古い場合に、それぞれ自分で構築する。
    サーバーはこれを送信しない。
    マップキャッシュの問題をデバッグするときは、このファイルを対象にする。
- インクタイプは `InkType.Load()`（`lua/splashsweps/shared/inktype.lua`）
    により、インクマテリアル `materials/splashsweps/inks/**/*.vmt` から読み込まれる。
    別個の JSON コンテンツディレクトリからは読み込まれない。
    インクシェイプは `InkShape.Load()` により `materials/splashsweps/inkshapes/**/*.vmt` から読み込まれる。
    これらのフォルダを列挙するのはサーバーだけで、サーバーは `PlayerInitialSpawn`（`server/autorun.lua`）でその一覧を送信する。
    各クライアントは、一覧にある VMT のうち自分が持っているものを読み込み、`InitPostEntity` で同じインクタイプと同じインクシェイプを同じ順序で定義する。
    持っていないものは、エラーとして描画する（`materials/splashsweps/inkerror.vmt`、`error` テクスチャ）。

## 実行時とデバッグ時の注意点

- 大きなマップは、実際の負荷試験になる。
    `README.md` は、32 ビット版 GMOD が一部の大きなマップでクラッシュしうることを明記している。
    ビルドや VRAM の上限を除外するまで、こうした報告を通常のロジックの回帰として扱ってはならない。
- マップ読み込み後に塗りが動かなくなった場合は、ゲームロジックに手を入れる前に、生成済みのキャッシュファイルを確認する。
    キャッシュの再構築は `MapCache.ReadFile` によって制御されており、
    同関数はファイル先頭の `ss.CACHE_VERSION`（`shared/autorun.lua`）と、ファイル先頭にある BSP ヘッダーのマップリビジョン（`BSP.ReadRevision`）を確認する。
- クライアントは、実行時に `lua/splashsweps/client/autorun.lua` で HDR と LDR のライトマップ情報のどちらを使うかを選ぶ。
    ライティングやサーフェスの不一致は、シェーダーの計算ではなく、キャッシュの選択の問題である場合がある。
- マルチプレイヤーのテストには、`README.md` に由来するアセット配布上の制約がある。
    すべてのプレイヤーがアドオンのアセットを必要とする。
    あるクライアントだけでマテリアルが欠けていると、コードのバグに見えることがある。
- クライアントの準備完了は、プレイヤーのスポーンではなく、明示的なネットワーク状態である。
    `Players.Ready`（`lua/splashsweps/shared/players.lua`）
    は、クライアントが `SplashSWEPs: PlayerInitialSpawn` を送信して初めて更新される
    （`client/autorun.lua`、`server/playerconnection.lua`）。

## MCP ブリッジ経由での実行

- MCP 経由のセッションは、ゲームウィンドウがフォーカスされていない状態で実行される。
    フォーカスがないときに適用されるフレームレート制限（`fps_max_nofocus` など）は、`gmod` MCP サーバーの `cvar_state_cl` ツールで読み取れるが、その値は環境に依存する。
    固定値を仮定したり文書化したりしてはならない。

## 用語

名前とコメントでは、次の用語を使う。

- ink type: ネットワーク上のインデックスで識別される、インクの種類。
- ink material: インクタイプを定義する、`materials/splashsweps/inks` 配下の VMT。
- ink mesh material: ワールドのジオメトリ上に塗りを描くメッシュのマテリアル（`InkMeshMaterial`、`InkMesh`）。
- ink sprp material: スタティックプロップ上に塗りを描くマテリアル（`StaticPropBuilder`）。
    「Sprp」と「StaticProp」はどちらもスタティックプロップを意味する。
- underlay: 塗りの下にあり、塗りを通して見えるマテリアル（`UnderlaySync`）。
- paintable grid: サーバーとクライアントが塗りを検出するために使う、グリッド状のデータ（`PaintableGrid`）。
- ink shape texture: インクシェイプ VMT のテクスチャ（`InkShape.Texture`）。
    そのチャンネル `InkShape.Channel` がシェイプを描く。
- ink shape mask: サーバーとクライアントが paintable grid を更新するために使う、二値化したインクシェイプのテクスチャ（`InkShape.Mask`）。
- ink map: 塗りが描画されるレンダーターゲット。
    `InkMapSnapshot` は、バッチを描画する前に取られるそのコピーである。
- paint atlas: 塗りマテリアル（`drawink`）が、塗りをインクマップに描くときに読み取る、インクマテリアルのテクスチャとインクシェイプのテクスチャのアトラス（`PaintAtlas`）。
- ink detail atlas: インクマテリアルのディテール画像のアトラス（`InkDetailAtlas`）。
    その下にインクデータがある。
- ink data: インクディテールアトラス内のテクセル。
    インクタイプのパラメータを保持し、インクタイプごとに 1 列、パラメータスロットごとに 1 テクセルを使う（`InkData`）。
- face: `LUMP_FACES` にある BSP の面。
    face index は、その lump へのインデックスである（例: `FaceLumpIndex`）。
- surface: `PaintableSurface.Surfaces` にある塗れるサーフェス、または face から作られた `MapCache.Surfaces` のレコード。
    `PaintableSurface.Surfaces` には、レコードから作られたサーフェスが同じ順序で入っており、その後にスタティックプロップのバウンディングボックスの側面が続く。
    surface index は `PaintableSurface.Surfaces` へのインデックスであり、そのレコードから作られたサーフェスについては `MapCache.Surfaces` へのインデックスでもある。
- side: スタティックプロップのバウンディングボックスの一つの側面（`PaintableSurface.StaticPropBoxSide`。
    `PaintableSurface.BoxSideTemplate` から作られる）。
    サーフェスではあるが、face ではない。
- batch: 1 つの `IMesh`（`VertexBatches`）に書き込まれる頂点のまとまり、または一度にインクマップへ描かれる塗りのまとまり。
    BSP モデルのインクメッシュはバッチではない（`InkMesh.ModelMeshes`）。
- ink contact: エンティティがサーフェス上のインクと接触している状態（`InkContact`、`ContactState`、`shared/contact/`）。
    名前とコメントでは "touch" ではなく "contact" を使う。

## コード規約

- モジュールファイルは `local M = ss.module "<its import path>"` で始まり、`return M` で終わる。
    ホットリロードを越えて保持すべき状態は `ss.state("<its import path>", { ... })` に置く。
    クラス型のモジュールは自分自身をメタテーブルとする（`M.__index = M`、コンストラクタ `M.new`、メソッド `function M:Method()`）。
    例は `client/mapload/rbtree.lua`。
    ファイル読み込み時に、インポートしたモジュールのフィールドをローカル変数へコピーしてはならない。
    ホットリロードはモジュールテーブルのフィールドを差し替えるため。
- マップキャッシュのレコードは `lua/splashsweps/shared/mapcache/mapcache.lua` で定義する。
    `BinaryStruct.Define` によるバイナリ構造体であり、フィールドはファイル内の順序で列挙する。
    `MapCache.<Record>.new()` で作成し、その `new` の `---@type` はその定義の直前に置く。
    すべてのフィールドを書き込み、キャッシュを構築するコードは、各配列の前に長さフィールドを設定する。
    要素が 0 個の配列は nil として読み込まれる。
    キャッシュファイルは `MapCache.WriteFile`、`MapCache.CompressFile`、`MapCache.ReadFile` を通してのみ書き込み・読み込みを行う。
- 型は LuaLS の `---@class` で宣言し、それを作成するファイルに属する。
    モジュールテーブルは `ss.<M>Module`、その状態は `ss.<M>Module.State` とする。
    ここで `<M>` はそのモジュールがインポートされる名前である。
    ただしクラス型のモジュールのテーブルは、そのクラス `ss.<M>` である（例: `ss.RBTree`）。
    モジュールの主要な型（例: `ss.InkType`、`ss.Paint`）と、他のアドオン向けのインターフェース（`ss.I<Name>`）は `ss.<Name>` とする。
    モジュールのそれ以外の型は `ss.<M>.<Name>` とする。
    メソッドを持たない型は、そのファイル内で作るテーブルリテラルである（別のファイルが作る場合に限り `M.new` として公開する。
    例: `PaintableGrid.new`）。
    メソッドを持つ型だけがクラス型のモジュールになる。
    状態を持つモジュールは、そのテーブルをモジュールのフィールドとして公開し（例: `InkType.Types`）、スカラー値はゲッターで公開する（例: `InkType.GetNumBits()`）。
- ローカル変数、引数、ローカル関数に、Lua の組み込み要素や GMOD API と同じ名前を付けてはならない。
    例としては、グローバル（`include`）、ライブラリ（`surface`、`list`、`draw`）、標準ライブラリの関数（`math.floor`、`string.format`）がある。
    ただし `local floor = math.floor` のように、まさにその対象の別名である場合は除く。
    床に関する値を持つローカル `floor`、サーフェスを保持するローカル `surface` は認められない。
    `surfaces` のように、そうした語を含むだけの名前は問題ない。
    シェーダーにも同じことが当てはまる。
    変数、引数、関数、マクロに、`distance`、`length`、`step` などの HLSL 組み込み関数の名前を付けてはならない。
- `SplashSWEPs` テーブルは、モジュールローダーと、`shared/autorun.lua` で代入される共有定数を保持する。
    それ以外の状態や関数を追加してはならない。
- 他のアドオンは、登録関数ではなくモジュールによってインクタイプを拡張する。
    インクマテリアルは、インク機能モジュール（`ss.IInkFeature`）を `$features` に指定する。
    その `InkDetailUpdate` プロキシは、アップデータモジュール（`ss.IInkDetailUpdater`）を `updater` キーで指定する。
- 1 つのファイルが 1 つの責務を持つ設計を優先する。
    状態は、それを書き込むモジュールの `ss.state` に置く。
    他のファイルは、そのモジュールのフィールドやゲッターを通して読む。
- フック、ネットレシーバー、コンソールコマンドを登録するだけのファイル
    （例: `client/render/inkpass.lua`、`shared/contact/player.lua`）は、モジュールにせず、それぞれの realm の `autorun.lua` から読み込む。
    他の場所から include してはならない。
- `ss.state` と `autorun.lua` のブートストラップブロックは、ホットリロードの境界である。
    フィールドごとの `or {}` による再初期化ガードを追加してはならない。

## 検証とツール

- リポジトリにテストスイートや CI の lint・型チェックのワークフローはない。
    `.github/workflows/actions.yml` は、`master` への push 時に `git archive` の zip をアップロードするだけである。
- 編集時には正しい LuaLS の realm 設定を使い、エラーだけでなく警告も確認する。
    `.luarc.server.json` は `lua/autorun/client` と `lua/splashsweps/client` を
    無視対象として扱い、`.luarc.client.json` は対応するサーバー側のパスを無視する。
- LuaLS のチェックはリポジトリのルートから実行し、リポジトリの設定を使う場合は `--check=.` をワークスペースとして維持する。
    `.luarc.client.json` と `.luarc.server.json`
    の相対的な `workspace.ignoreDir` と `workspace.library` の項目は、そのワークスペースの形を前提に書かれている。
- ゲートとして使う LuaLS コマンド:
    `lua-language-server --check=. --configpath=.luarc.client.json --checklevel=Error --check_format=pretty` および
    `lua-language-server --check=. --configpath=.luarc.server.json --checklevel=Error --check_format=pretty`。
- 警告を確認するときは、同じ realm のコマンドを `--checklevel=Error` で絞り込まずに再実行する。
    その後、生成された型ライブラリがないことによる環境起因のノイズを、実際のコード警告から区別する。
- `lua/types/` は gitignore されている生成物だが、両方の `.luarc.*.json` からワークスペースライブラリの入力として参照されている。
    型が存在するまで、クリーンなクローンでは診断結果が異なる場合がある。
- 変更されたファイルが、自動生成による機械的な差分や一時的な値に見えるからといって、元に戻したり正規化したりしてはならない。
    プロジェクトのルールやユーザーの依頼が求める場合にのみ戻す。
    それ以外はそのままにする。
    次のものは、機械的な差分に見えても意図されたものである。
    - `shaders/src/build.ps1` が `materials/splashsweps/shaders/*.vmt` に書き込む、
        番号付きのシェーダー名（例: `splashsweps/2_inkmesh_ps30`）と、それが書き出す `.vcs` ファイル。
        GMOD の実行中にホットリロードの対象となるためである。
    - シェーダーマテリアルのスタブにあるサンプラーのバインディング（例: `$texture7 "shadertest/cubemap"`）。
        シェーダー入力のプローブである場合がある。
    - `lua/weapons/weapon_splashsweps_test.lua` の半径、インクタイプ、デバッグの調整。
        ゲーム内スモークテストの操作部である。

## シェーダーのビルドとホットリロード

- シェーダーのコンパイルには、リポジトリのラッパーを `shaders/src` から実行する。
    ラッパーが指定ファイルをカレントディレクトリから探すためだ。実行例:
    `pwsh -ExecutionPolicy Bypass -File build.ps1 debug_vs30.hlsl`
- `shaders/src/build.ps1` は、与えられたシェーダーファイルだけを、与えられた順序でコンパイルする
    （例: `build.ps1 inkmesh_vs30.hlsl inkmesh_ps30.hlsl`）。
    `$vertexshader` または `$pixshader` がビルドされたシェーダーを
    参照するすべての `materials/splashsweps/shaders/*.vmt` を書き換え、`shaders/fxc/splashsweps/*.vcs` を書き出し、
    GMOD の実行中にホットリロードするため `.vscode/refresh_count_{vs,ps}.txt` を増やす。
    もう一方のステージはビルドしない。
    頂点シェーダーからピクセルシェーダーに渡されるデータが変わったときは、両方をビルドする。
- GMOD がシェーダーファイルをメモリに読み込むのは、そのシェーダー名が初めて読まれたときだけである。
    `build.ps1` のホットリロードがスタブマテリアルに対して機能するのは、そのシェーダーを参照するすべての VMT に、新しい番号付きシェーダー名を書き込むからである。
    `CreateMaterial` で作られたマテリアルには、この VMT の書き換えは自動では行われない。
    コンパイル後は、稼働中の `IMaterial` を
    `SetString("$vertexshader", "splashsweps/<numbered>_..._vs30")`、
    `SetString("$pixshader", "splashsweps/<numbered>_..._ps30")` で更新し、その後 `Recompute()` を呼ぶ。
- `shaders/src/build.ps1` のシェーダーコンパイルを並列に実行してはならない。
    ラッパーは共有の中間・出力パスを使うため、自分自身と競合しうる。
    複数のシェーダーファイルは、1 回の呼び出しにまとめて渡す。
    その場合は与えられた順にコンパイルされる。
