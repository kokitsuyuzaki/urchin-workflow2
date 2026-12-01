# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ウニ（Sea Urchin）のシングルセルRNA-seq解析ワークフロー。Snakemakeで管理され、Singularityコンテナ内で実行される。8サンプル（SeaUrchin-scRNA-01〜08、18hr/36hr/96hr/27hr/48hr/72hr/DAPT_96hr/TPHMO_96hr）を2つのリファレンスDB（hpbase, echinobase）に対して解析する。

## ワークフロー実行

各ワークフローは個別の `.smk` ファイルとして定義され、順番に実行する必要がある:

```bash
# ローカル実行（順番に実行すること）
snakemake -s workflow/download.smk -j 4 --use-singularity
snakemake -s workflow/gtf.smk -j 4 --use-singularity
snakemake -s workflow/preprocess.smk -j 4 --use-singularity
snakemake -s workflow/cellranger.smk -j 4 --use-singularity
snakemake -s workflow/seurat.smk -j 4 --use-singularity
snakemake -s workflow/doublet.smk -j 4 --use-singularity
snakemake -s workflow/trajectory.smk -j 4 --use-singularity
snakemake -s workflow/velocity.smk -j 4 --use-singularity
snakemake -s workflow/plot.smk -j 4 --use-singularity
snakemake -s workflow/report.smk -j 4 --use-singularity
snakemake -s workflow/celltyping.smk -j 4 --use-singularity
```

クラスタ実行時は `--cluster qsub`（OGE）または `--cluster sbatch`（Slurm）と `--latency-wait 600` を追加。

ドライラン: `snakemake -s workflow/<name>.smk -n`
DAG可視化: `workflow/dag.sh`

## アーキテクチャ

### ディレクトリ構成

- `workflow/` — Snakefileルール定義（`.smk`）。統一的なSnakefileは無く、11個の独立した `.smk` ファイルが順序依存で連携
- `src/` — 実際の解析スクリプト。シェルスクリプト（`.sh`）がエントリポイントとなり、R（`.R`）またはPython（`.py`）スクリプトを呼び出すパターン
- `src/Functions.R` — R解析で共通利用されるライブラリ読み込み、マーカー遺伝子リスト、サンプル名・色定義などの共有設定
- `data/` — 入力データ（ゲノム、アノテーション、遺伝子名マッピング）
- `output/` — 解析結果。`output/{db}/{sample}/` の構造
- `benchmarks/`, `logs/` — Snakemakeのベンチマーク・ログ出力先
- `plot/` — DAG図や解析プロット
- `report/` — HTMLレポート

### パイプライン構造

1. **データ取得** (download) → **GTF前処理** (gtf) → **前処理** (preprocess)
2. **CellRanger** (cellranger) — mkref + count
3. **Seurat解析** (seurat) — 個別サンプル解析 + データ統合 + マーカー検出
4. **ダブレット検出** (doublet) — scDblFinder
5. **軌跡推定** (trajectory) — Monocle3
6. **RNA速度** (velocity) — Velocyto → scVelo → Velociraptor
7. **可視化** (plot) + **レポート** (report) — scTGIF
8. **細胞型アノテーション** (celltyping) — マーカー遺伝子ベースの手動分類

### コンテナ

- `docker://litd/docker-cellranger:v7.0.0` — CellRanger関連
- `docker://koki/urchin_workflow_seurat:20230111` — R/Seurat解析
- `docker://koki/urchin_workflow_bioconda:20220527` — GTF前処理
- `docker://koki/urchin_workflow_velocyto:20220527` — Velocyto
- `docker://koki/urchin_workflow_scvelo:20230111` — scVelo (Python)

### src/ のパターン

各解析ステップは `.sh` → `.R`/`.py` のペアで構成される。`.sh` はSnakemakeから呼ばれるラッパーで、コマンドライン引数（wildcards: db, sample等）を受け取り、対応するR/Pythonスクリプトに渡す。`_integrated` サフィックスは統合解析用のスクリプトを示す。

## 要件

- Snakemake >= 6.5.3
- Singularity >= 3.8.0
- Bash 4.x+
