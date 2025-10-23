# Mascat: **M**anipulating **U**niversal **Sc**hematics of **A**bstract **T**ables

データフレーム処理のためのデータフロー指向ツール・プログラミング言語

A Data-Flow-oriented Tool and Programming Language for Manipulation of DataFrames

## 概観 - Overview

Muscatは、(sedやAWKなどの)データ処理用言語と(LabVIEWやLucidなどの)データフロー指向言語との間の子のような、(ツール及びそのための)プログラミング言語である。データフロー指向のパラダイムに基づいて、(YAMLやCSVなどのデータにおける)データフレームをターミナル上のコマンドやシェルスクリプトのように操作出来る環境を提供する言語である。但し、データフロー指向と言いつつも単一スレッド実行であり、かつレジスタファイルを持つ仮想マシンで動作する。

Muscat is a tool and a programming language, akin to a crossbreed between a data-processing language (such as sed or AWK) and a data-flow-oriented language (such as LabVIEW or Lucid). It provides an environment for manipulating data frames (in formats such as YAML or CSV) in a similar way to commands or shell scripts on a terminal, based on a data-flow paradigm. However, although it claims to be a data-flow-oriented language, but also it runs on a single thread and works on a virtual machine with a register file.

## CLIインターフェース - CLI Interface

CLIコマンドは `fm` (DataFrame Mill に由来)

CLI command is `fm` (originates from DataFrame Mill)