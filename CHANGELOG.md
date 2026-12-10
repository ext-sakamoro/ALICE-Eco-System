# Changelog

All notable changes to ALICE-Eco-System will be documented in this file.

## [Unreleased]

### Security
- `scripts/lock_audit.py` と試験、`.github/workflows/lock-audit.yml` を追加: 追跡している Cargo.lock を cargo audit で読み、脆弱性と unmaintained / unsound の通知で fail する (main / ci/ の push と週 1 回) 受け入れは `.cargo/audit.toml` に期限と理由を書いた行だけ: paste 1.0.15 (RUSTSEC-2024-0436、wgpu-hal / metal 経由) と zvariant 5.15.1 / zbus_names 4.3.5 / zvariant_derive 5.15.1 (RUSTSEC-2026-0370 / 0371 / 0372、egui-winit の Linux の画面読み上げ対応 accesskit_unix 経由、どれも最新版) を 2027-03-09 まで preflight も今の生成器で作り直す
- alice-view を 0.4.0 (egui 0.38) へ ttf-parser (RUSTSEC-2026-0192) が lock から外れる 同じ更新で lock の alice-sdf / alice-lol / alice-det-math / alice-zip / alice-ephemeris が各 main へ進む
- alice-browser を main 3055c00 へ (Cargo.lock のみ) egui 0.38 / accesskit 0.24 への更新で quick-xml 0.30 (RUSTSEC-2026-0194 / 0195) と fxhash (RUSTSEC-2025-0057) が lock から外れる ttf-parser (RUSTSEC-2026-0192) は alice-view の egui 0.31 経由で残り、View の更新で外す gpu-allocator 0.28.0 の windows を wgpu-hal 30 と同じ 0.62.2 に揃える (ALICE-Browser と同じ、dx12 backend の build のため)
- serde_json を 1.0.157 へ (RUSTSEC-2026-0649 / 0650 / 0659、Cargo.lock、他の依存は動かしていない)
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock、他の依存は動かしていない)
- bincode (RUSTSEC-2025-0141、保守されていない) が依存の graph から無くなった lock の alice-token を main fc1bbc8 (1.0.1、bincode 1.3.3 を引かない) に、alice-sdf を main 62de0060 (bincode 2.0.1 を引かない) に上げ、alice-sdf が要る alice-det-math を 9b6538aa に (src の変更なし、conformance の文書だけ) 他の package は動かしていない alice-sdf の semantics identifier が変わるので、`deliver_asset` がメモリ上に作る .asdf の header の識別子 (byte 16..48) は新しい alice-sdf のものになる header の他の field と本体の bytes は変わらない (fixture の試験は本体と header を固定し、識別子は lock の alice-sdf の `SDF_SEMANTICS_ID` と比べる)
- tokio を 1.53.3 に上げる (RUSTSEC-2026-0386、`AsyncFd` の unsound、1.53.3 で修正) tokio 1.53.3 が要求する mio 1.2.4 / socket2 0.6.5 / tokio-macros 2.7.2 も上がり、tokio-macros が引く syn 3.0.9 が加わる それ以外の package の版と依存の辺は変えない `Test (public siblings)` が固定する sibling の組で解決した

### Added
- CI: 共有の `scripts/alice_dup_check.py` を持つ (検査器自身の試験と、この build の本体の検査)
- `scripts/lock_git_revs.py` と test: Cargo.lock で 1 つの alice-* package が 2 つ以上の git revision から link されていたら失敗する (比較件数 0 と読めない lock は exit 2) CI の `Test (public siblings)` が `cargo test` の後に実行し、test は `Docs and crate index` (3 OS) と `scripts/preflight.sh` が実行する
- CI: job `Test (public siblings)` 公開の sibling 85 個を固定の commit でこの repository の隣に checkout し、`cargo test` を走らせる (公開でない sibling は checkout で落ちる) 失敗した試験がある時と、通った試験が 1909 本より少ない時は失敗する `ci/**` への push でも走る `scripts/preflight.sh` (`--quick` 無し) も同じ試験と下限を見る `ALICE-Physics` は package 名が `alice-physics-core` に変わる前の commit に固定している `Cargo.lock` はこの sibling の組で作り直した
- `docs/crate-index.tsv` と `scripts/readme_index.py`: README の crate 索引の元データと検査器 `--check` は README の表と TSV の一致 (CI、3 OS)、`--online` は TSV と各 repository の一致 (public か、Cargo.toml の license、crates.io の公開状況、索引に無い public crate repository) を見る `crate-index.yml` が TSV の変更時と毎週実行する 比較件数 0 は失敗
- `scripts/docs_lint.py` と test: 公開文書と追跡 file の語彙、CHANGELOG の版見出しを検査 (CI、3 OS)
- `docs/DEMOS.md`: 3 本の pipeline demo (`cargo run` / `sdf_delivery` / `game_pipeline`) の説明を README から移した build には隣に置く公開の sibling の repository が要ることを書いた (公開されていない crate を使う bridge は下の Removed で外した)

### Changed
- rust-toolchain.toml を 1.92.0 から 1.98.1 へ (alice-browser の egui 0.38 が rustc 1.95 以上を要求する)
- 依存: alice-sync の要求を `"0.10"` に、alice-ledger を `"0.4"` に、alice-risk を `"0.3"` に、alice-presence を `"0.3"` に、alice-signal を `"2"` に上げ、alice-physics の要求を `">=4, <6"` に広げ (lock は 4.0.0 のまま、5.0.0 でも解決できる)、lock の ext-sakamoro の git package をすべて各 main に揃えた (alice-sign 0.3.1 が 1 版だけ link される、alice-fix は 38194b8) 上げた crate の鍵と署名の型は alice-sign 0.3 のものになるが、この crate の bridge はそれらの型を直接使わないので src は変わらない
- **破壊的変更 (0.4.0)**: `bridge_simd` の `simd_to_physics_gravity` / `simd_to_sdf_distances` / `simd_to_ml_weights` は `Result<_, alice_simd::CapacityOverflow>` を返す alice-simd 2.0.0 の `AlignedVec` が拡張で panic せず error を返すようになったのに合わせ、配置できない大きさ (`usize::MAX` 個など) を panic でなく値で返す 値の計算と bit は変わらない
- `deliver_asset` がメモリ上に作る .asdf の本体を bincode 1 でなく alice-serial の bincode1 (bincode 1 の layout、上限 256 MiB) で書く bytes は同じ: 変更前に bincode 1.3.3 で書いた 4 本の fixture (`tests/fixtures/asdf_delivery`、球 / 2 形の面 / smooth・subtract・rotate の木 / 40 段の union の鎖) がそのまま通る 符号化は `encode_asdf` に分けた (挙動は同じ) bincode の依存を外した (lock の alice-token と alice-sdf がまだ bincode を引くので、次の変更で上げる)
- 依存: alice-websocket の要求を `"3"` にし、lock を 3.0.0 (branch main、705a5aa) にする (2.x と 3 の両方を受ける `">=2, <4"` の橋を経て、ALICE-Sync と同じ 3 に揃えた) 3.0.0 では mask の源の失敗を panic でなく `WsError::Mask` で返す (`MaskSource::fill` が `Result` を返す) この crate は mask の源を実装しないので code は変わらない
- 依存: alice-text の要求を `"3"` にし、lock を 3.0.0 (28de466) と alice-serial (4a44974、Text 3 が payload を書くのに使う) に上げた alice-zip と alice-det-math の rev は据え置き (cargo update が先頭へ動かした分を --precise で戻した) Text 3 は bincode を引かないが、この crate はまだ alice-sdf と alice-token / 自身の直接依存から bincode を引く (移行の最後の段で外す)
- 依存: alice-text の要求を `">=2.0.0, <4"` に広げる (ALICE-Text 3.0.0 への移行の橋、lock は 2 のまま) Text 3.0.0 は保存する payload を alice-serial の bincode1 で書き (byte は同じ)、多言語表の map を順序付きにする この crate は 3.0.0 で build と試験が通る (既定の feature、1913 件)
- 依存: alice-db を 0.7 に、alice-zip (`alice_core`) を 0.12 に、alice-edge を 0.5 に上げる (alice-zip 0.12 は展開に上限を必須にした版、この crate は圧縮だけを使い展開を呼ばない alice-db 0.7 は blob の格納形式が変わる版で `AliceDB::open` はそのまま) 識別子は動かない (`DB_SEMANTICS_ID` は不変、この crate は peer の識別子を固定していない)
- alice-llm を 5.0.0 (e8b8a1df) に上げ、要求を `"5"` にした (Cargo.lock は alice-llm の行だけ)
- alice-llm の要求を `"4"` から `">=4, <6"` に広げた (Cargo.lock は 4.0.0 のまま、5.0.0 の着地後に上げる)
- 依存: `alice-trt` を 4.0.0 (ALICE-TRT main dc9f93cf) に上げ、版の要求を `"4"` にした lock は alice-trt の行だけ変わる (`cargo update -p alice-trt` は windows-sys を範囲で引く package の辺も組み替えたので、その行だけを書き換え `cargo metadata --locked` で整合を確かめた)
- 依存: `alice-trt` の版の要求を `"3"` から `">=3, <5"` にした (lock は 3.2.0 のまま) ALICE-TRT 4.0.0 (`GpuNeuralSdf::fit` が型付きの error を返す破壊的変更、この crate は ALICE-TRT の API を使わない) を main に取り込む前段で、取り込んだ後に `"4"` にして lock を上げる
- 依存: 全ての alice-* を隣の path でなく各 repository の git (`branch = "main"` と version) から引き、`Cargo.lock` が commit を記録する (CI は sibling を checkout せず `cargo test --locked`) `alice_core` (alice-zip) は crates.io の 0.5 をやめ ALICE-Zip (0.11) を git で、alice-sync は 0.8 lock の alice-* は 93 package で、全てが git の branch main から来て、alice-det-math / alice-sign / alice-zip などは各 1 つ
- **Breaking (bridge の型):** 各 crate の今の main に合わせた
  - `bridge_crypto::crypto_shard_to_db` は `Result<CryptoShardDbRecord, SssError>` を返し、`y_hash` (Y の値の hash) を `shard_hash` (`Shard::to_bytes` の byte 形式の BLAKE3、Y と split id と検査を含む) にした alice-crypto の `Shard` が Y の値を公開しなくなったため 長さは `as u32` で切らず、`u32` に入らない share は `SssError::SecretTooLong`
  - alice-sync 0.8 の入力は固定小数点 `InputFix` (64.64): `bridge_sync` の analytics / DB の payload hash は各軸の 16 byte で取り、`SyncPhysicsEvent::force_x` / `force_y` は `f32` に丸めず `InputFix` のまま渡す
  - `bridge_kinematics::kinematics_to_sync_input` は Intent の 8 byte を `movement[0]` の整数部に全部載せ (以前は 6 byte だけ運び 2 byte を落としていた)、`sync_input_to_kinematics` は `Option<Intent>` で、小数部のある値や他の軸が 0 でない frame を断る `pipeline` の mocap は同じ関数を使う (同じ詰め方の写しを消した)
  - alice-legal の hash が 32 byte になった: `bridge_legal` / `bridge_legal_cross` の `title_hash` / `actor_hash` / `entry_content_hash` / `entry_hash` を `u64` から `[u8; 32]` にし、content hash の key に 32 byte をそのまま入れる (切り詰めない) イベントの種類の byte は `bridge_legal::audit_kind_byte` の 1 か所にし、`DocumentAnalyzed` = 8 / `TemplateCompiled` = 9 を足した (wildcard なし) `LegalAuthRecord::is_write_event` は網羅の match で、`TemplateCompiled` は書き込み、`DocumentAnalyzed` は読み取り
  - alice-sdf の `Sdf2dNode::UnevenCapsule`: `Sdf2dViewDescriptor` は種別 13、外接は 2 つの端の円の外接の合併 (試験 `test_sdf_2d_uneven_capsule_to_view_descriptor`)
- CI: lock の検査の段が、alice-* が path・registry・固定 revision・tag から来るものを 1 つでも含む時、alice-* が 2 つ未満の時、alice-det-math が 1 つでない時に失敗する `scripts/alice_dup_check.py` の本体の検査 (同じ alice-* を 2 回 link したら失敗) を CI に繋いだ path の依存を 1 本戻すと両方が失敗することを確かめた
- 依存: CI の ALICE-Kinematics の pin を b2e2faca から e89e428 (0.4.0) に上げる 0.4.0 の CCD は各関節を骨の根元で回すので、腕の IK の結果の bits が変わる 試験 `bridge_kinematics::tests::keyframes_reach_reachable_targets` (既知の姿勢の先端を目標に 1 cm 未満、ALICE-Kinematics の届く目標の oracle と同じ上限) と `keyframes_are_the_recorded_bits` (この bridge の IK の出力 bits、Kinematics の算術が変わると動く) を足し、`KinematicsPhysicsState::joint_positions` の doc を「各骨の先端」に直した
- Licence: `AGPL-3.0-or-later OR LicenseRef-Commercial` → `LicenseRef-Proprietary`
- README / BRAND_GUIDELINES / src/lib.rs の licence の記述を、crate ごとの licence は各 repository の `Cargo.toml` と `LICENSE*` にあるという書き方に直した (特定の licence model の列挙はしない)
- `LICENSE-COMMERCIAL.md`: 商用 license が含まない物の説明を hub に合わせた 「optional の feature が AGPL の crate を引くことがある」を「この crate は AGPL の ALICE crate に (optional の feature だけでなく) 依存し、それらは closed-source で使うには各々の商用 license が要る」に直し、商標の参照先を存在しない `TRADEMARK_NOTICE` から `BRAND_GUIDELINES.md` に直した
- **license を `MIT OR Apache-2.0` から `AGPL-3.0-or-later OR LicenseRef-Commercial` に変えた** hub は AGPL の crate に (optional でない依存として) 依存するので、それに合わせた `LICENSE-AGPL` (AGPL v3 の全文) と `LICENSE-COMMERCIAL.md` (他の ALICE crate と同じ商用 license の案内) を足し、`LICENSE` (MIT) と `LICENSE-APACHE` を外した README の badge と License の節、CONTRIBUTING の MIT の crate の例から Eco-System を外した 索引の各 crate の license は変わらない
- 依存: ALICE-Sign を git で固定する sibling 11 個 (Container / CRM / ERP / HRM / LMS / Settlement / VCS / DNS / Ledger / Queue / Risk) の固定 commit を、alice-sign を ALICE-Sign の main `6b79a0ba` に揃えた各 main に動かした lock では alice-sign が 3 つの revision (`5420e71f` / `b2c80d06` / `6b79a0ba`) から link されていたが、1 つになった (lock の変更は alice-sign の entry だけ)
- `bridge_auth` の試験: `alice-auth` の `Identity::sign` が `Result<AliceSig, SignError>` を返す (予約接頭辞 `alice-auth/` で始まる message には署名しない) のに合わせ、試験の message `b"hello"` の署名を `expect` で取り出す 公開 API の変更なし
- 依存: lock を sibling の main に合わせ、yank 済みの `zip` 2.4.2 (`alice-train` 経由、9.0.4 へ) と `spin` 0.9.8 (0.9.9 へ) を外した この変更の時点では CI が crate を build しなかった (path 依存の sibling 185 個が要った) ので、lock の古さと yank は CI に現れていなかった (lock は上の Added の CI の job を入れる時に、公開の sibling 85 個で作り直した)
- `bridge_analytics`: `alice_analytics::prelude` はどの公開版にも無く、使っている 2 つの型を `alice_analytics::sketch::{HyperLogLog12, DDSketch256}` から import する (挙動は同じ)
- **`bridge_presence` / `bridge_presence_cross` を `alice-presence` 0.2 の Ed25519 challenge-response に移した (意味が変わる)** 0.1 の `CrossingRecord::is_fully_verified` と `ZkProof::verified` は証明する側が書いた flag を読むだけで、誰でも偽造できた `fully_verified` は `verify_record(record) == VerifyResult::Valid` (両者の署名・近接・識別子 hash を検証する)、`proof_a_valid` / `proof_b_valid` は各 proof の署名を record の transcript と proof が持つ challenge で検証した結果 (challenge が今回の検証者の発行したものか、つまり再送でないかは検証する側の責任で、ここでは確かめない) `CrossingStatus::Verified` は `status()` がもう返さないので、status の byte 2 は現れない 判定と hash の入力が変わるので、`content_hash` の値も変わる (値を固定した試験や golden は無い) 試験: 片方の署名を偽造すると検証されない、両方の署名が通っても識別子の hash (record の `content_hash` か近接の proof の hash) を変えると `fully_verified` は偽で、検証だけが違う 2 つの record は analytics の `content_hash` が異なる
- **`presence_identity_to_auth_token(&IdentityCommitment)` を `presence_proof_to_auth_token(&ChallengeProof, &Challenge, transcript, timestamp_ns) -> Result<PresenceAuthToken, ProofError>` に置き換えた (破壊的変更)** `IdentityCommitment` は FNV の commitment で何も認証しないため `alice-presence` から消えた 新しい関数は、検証者の challenge と transcript に対して署名が通った proof にだけ token を出し、偽造・別の challenge (再送)・別の encounter の transcript・相手の proof には `ProofError` を返す token は公開鍵・challenge・時刻の FNV 識別子を持つ (認証は token を出す前の署名検証) 試験は `Identity::from_seed` で鍵を作り、偽造と再送で token が出ないことを確かめる
- README を crate 索引中心に改稿 掲載は public の Rust crate repository (hosted service の repository を除く) で、license は各 Cargo.toml の値、版数は本文に書かず crates.io の badge で表示する 旧 README の版数のずれ、公開されていない repository への言及、存在しない repository 名を除いた
- **`bridge_physics` / `bridge_physics_scene_io` の test を `ManifoldConfig` / `PhysicsScene` の struct literal から `Default` / `new` に変更 (2026-09-30)** `PhysicsScene` は alice-physics 1.5.0 で既に `#[non_exhaustive]` なので、literal のままでは test が compile できなかった (E0639) `ManifoldConfig` は将来の付与に備えた予防 公開 API の変更なし
- crate 索引: license の列を `docs/crate-index.tsv` と README の表から外した (license は各 repository の Cargo.toml にあり、写しを持たない) `scripts/readme_index.py --online` は Cargo.toml に license があることを見る TSV の 1 行目は列名と一致しなければ失敗する 公開の crate repository 9 個 (ALICE-Identity / Markup / MQTT / OS-Keystore / Serial / Channel / Drone / Ephemeris / Font) を索引に足した 説明は各 Cargo.toml の description

### Removed
- **Breaking:** 公開されていない crate を使う module を外し、この crate は公開の crate だけに依存する bridge 48 module (`bridge_cross` を含む) と、`AlicePipeline::anime_production` / `AnimeProductionResult` / `MetaFontParams` の再公開、`bridge_edge` の Bridge 3 (`edge_to_semantic_threshold_event` と試験 3 本) を外した `bridge_edge_commercial` と `bridge_asp_commercial` も外した (どちらも依存の crate 名が合わず、feature を有効にすると compile できなかった) 外した module の試験 563 本は、公開されていない側の repository に同じ名前で在ることを確かめた feature はすべて外した (どれも公開されていない crate を有効にするだけだった: `animation` / `manga` / `print` / `content-creation` / `edge-commercial` / `streaming-protocol-commercial` / `neural` / `atoms` / `voice-commercial` / `enterprise`) 残る試験は 1909 本 `docs/DEMOS.md` / `README.md` / `CONTRIBUTING.md` の build と feature の説明を合わせた
- 依存: どこからも使われていない非公開の path 依存 62 個と、そのうち 1 つだけを有効にしていた feature `firewall` を外した `bridge_firewall` はその crate を使っておらず公開の crate だけで build できるので、feature なしで常に build される (file 内の `fnv1a` は試験だけが使うので `#[cfg(test)]` を付ける) 試験の名前と数は前後で同じ (2472) `Cargo.lock` は sibling を固定した CI の job を入れる時に作り直す
- **Breaking:** `bridge_physics` の Bridge 7 (`multiworld_to_analytics` / `MultiWorldAnalyticsEvent`) と試験 3 本を外し、`alice-physics` の `replay` feature を使わなくした (ALICE-Physics の責務分割で `multi_world` と `replay` が alice-physics から外れるため) `pipeline::AlicePipeline` は game tick の replay の記録を外し、`PipelineConfig` の `replay_path` と `num_bodies` (記録にだけ使っていた) を削除した 例 `game_pipeline` は replay の記録と再生 (旧 PHASE 6) を外し、ALICE-Sync の telemetry を ALICE-DB に保存して集計するところまでを示す (`docs/DEMOS.md` も同じ) この変更の時点では CI が crate を build しなかったので、`bridge_physics` は分割後の alice-physics に対して単独で build と試験をし、`pipeline` と例は rustfmt の構文検査だけを通した (CI の build と試験は上の Added の `Test (public siblings)` で入れた)
- 使われていない bridge module 6 本と、それに対応する lib.rs の pipeline 説明 2 件を削除
- build 生成物の `libbridge_*.rlib` 22 file を追跡対象から外し `.gitignore` に `*.rlib` を追加

### Fixed
- `sdf_2d_to_view_descriptor`: alice-sdf の `Sdf2dNode::FilledOutline` を型番号 14 で受ける (全 contour の点を囲む箱、点が無い時は空の箱) alice-sdf main と組むと match が網羅でなく build できなかった
- crate 索引: ALICE-SDF / ALICE-LOL / ALICE-DetMath / ALICE-Zip / ALICE-Analytics の license を各 Cargo.toml の値 `Apache-2.0` に合わせた (索引は `MIT OR Apache-2.0` のままだった) 索引に無かった public の crate repository の ALICE-Sign (`MIT OR Apache-2.0`) と ALICE-Law (`AGPL-3.0-or-later OR LicenseRef-Commercial`、crates.io には公開しない) を足した `scripts/readme_index.py --online` は 87 行と索引外の public repository 26 個を比べて差 0

## [0.3.4] - 2026-07-01

### Changed
- README: 25 crate の version + description を各 crate の現状に更新
  - 第 1 群 5: Blockchain v1.4.0 / Audit v1.3.0 / Space v0.6.0 / Signal v1.4.0 / Carbon v0.5.0
  - 拡張 5: PKI v1.2.0 / Legal v0.3.0 / Identity v1.2.0 / Ledger v0.3.0 / Quant v1.2.0
  - 追加 5: Settlement v0.2.0 / Medical v1.1.0 / DNS v0.2.0 / Payment v1.1.0 / FIX v0.2.0
  - v5 拡張 5: Bio v0.2.0 / Genome v1.1.0 / Compliance v0.2.0 / Risk v0.2.0 / Billing v0.2.0
  - v6 拡張 5: Logistics v1.1.0 / Semantic-Telemetry v0.2.0 / Edge-Firewall v0.2.0 / Queue v0.2.0 / Search v0.2.0
- 各 crate の Feature 欄に業界標準準拠 (RFC 3161 / W3C VC / MiFID-II / Basel III / SOC2 / GDPR / ISO 28000 / DICOM PS3.10 / EN-16931 / DNSSEC / GS1 EPCIS 2.0 / PCI-DSS 等) 反映

## [0.3.3] - 2026-02-26

### Changed
- README: SaaS Platform section expanded from 40 to 52 products (#40-#52 added)
- README: Added Observability, API Gateway, Backup, Digital Twin, VectorDB, Agent Platform, DataShield, Edge Runtime, Compliance, Workflow, Collab, FinCompliance, Experiment
- lib.rs: doc comment updated to reflect 52 SaaS services

## [0.3.2] - 2026-02-23

### Added
- 8 new bridge modules: physics_2d, physics_softbody, physics_scene_io, sdf_material, sdf_destruction, crypto, fix, risk
- 45 new bridges (411 → 456 total), 116 new tests (613 → 727 total)
- Physics v0.6.0 coverage: 2D physics, cloth/fluid/rope/deformable, scene I/O, multi-world, particle system
- SDF coverage: PBR material, destruction tracking, volume estimation, 2D primitives
- Financial domain: crypto key lifecycle, FIX order/execution, risk limits/margin/circuit breaker
- Cargo.toml: alice-sdf destruction feature enabled

## [0.3.1] - 2026-02-23

### Changed
- README: ALICE-Physics v0.4.0 → v0.6.0 (quality sweep: Debug/PartialEq/Display, CCD, 2D physics, cloth/fluid/rope)
- README: Added ALICE-SIMD v1.0.0 (shared SIMD & fast-math primitives, MIT)
- README: Added ALICE-DB-Enterprise v1.0.0 (security/audit, Proprietary)
- README: Added ALICE-Voice-Commercial v0.1.0 (semantic layer, Proprietary)
- README: Component count 55 → 58, ecosystem diagram updated
- Cargo.toml: description updated (51 → 52 crates)

## [0.3.0] - 2026-02-23

### Added
- 63 bridge modules connecting 51 ALICE crates
- 20 pipeline paths (A–U) orchestrating end-to-end workflows
- `pipeline` — `AlicePipeline` orchestration API for all paths
- `hash` — Shared FNV-1a utility
- Bridge modules for: analytics, animation, api, asp, atoms, auth, bio, browser, cache, cdn, climate, cloud-gateway, codec, container, cross, crypto, db, dns, edge, energy, firewall, fix, font, history, kinematics, ledger, legal, manga, ml, motion, neural, physics, presence, print, queue, risk, rtos, sdf, search, semantic-telemetry, settlement, space, sync, synth, text, trt, vcs, view, voice, zip
- Cross-domain bridges: bio_cross, climate_cross, energy_cross, history_cross, legal_cross, neural_cross, presence_cross, space_cross
- Feature-gated optional crates: animation, manga, print, firewall, edge-commercial, streaming-protocol-commercial, neural, atoms
- Re-exports of key types from all constituent crates
- 613 unit tests
