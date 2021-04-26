```shell
#カレントディレクトリの取得
SCRIPT_DIR = $(cd $(dirname ),pwd)

source $SCRIPT_DIR/Env.sh(環境設定ファイル)

#バッチ処理を呼び出す
Batch = BATCH_NAME

$JAVA [BatchController's path] $Batch 

result=$?

exit $result
```