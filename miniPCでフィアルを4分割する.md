### 特定のディレクトリに含まれるすべてのファイル、ディレクトリの一覧を再帰的に取得する
https://note.nkmk.me/python-glob-usage/
* すべてのファイル、ディレクトリの一覧：<ディレクトリ名>/**
* 再帰：　recursive=Trueを指定

```
print(glob.glob('temp/**', recursive=True))
# ['temp/', 'temp/[x].txt', 'temp/aaa.text', 'temp/dir', 'temp/dir/sub_dir1', 'temp/dir/sub_dir1/98.txt', 'temp/dir/sub_dir1/ccc.text', 'temp/dir/987.text', 'temp/dir/bbb.txt', 'temp/dir/sub_dir2', 'temp/dir/sub_dir2/ddd.text', 'temp/1.txt', 'temp/12.text', 'temp/123.txt']

```
glob モジュールの glob メソッドで簡単にファイルパスの配列を取得できる。    
https://weblabo.oscasierra.net/python/python3-beginning-file-list.html

### .mkvファイルのみ抽出 + 更新中のファイルを除外 + split済みのファイルを除外
```
def process(video_directory):
    pattern = r'-\d{2}\.mkv$'

    try:
        for p in glob.iglob(video_directory, recursive=True):
          if os.path.splitext(p)[1] == '.mkv':
              if not(os.path.basename(p).startswith(datetime.datetime.today().strftime("%Y%m%d_%H"))): #更新中のファイルを除外する
                if not(re.search(pattern, p)): #split済みのファイルを除外
                    split_video(p)
                    remove_original_video(p)  #元のファイルを削除
    except Exception as e:
        print(e)
```

> glob()メソッドはパスのリストを生成する。
> ファイルやディレクトリが少なければ特に気にする必要はないが、抽出したパスをfor文などで処理する場合は、リストではなくイテレータを使ったほうがメモリ使用量が抑えられる。
> iglob()を使うとイテレータが返される。引数はglob()と同じでrecursiveも使える。


### 正規表現でsplit済みのファイルを除外
https://techplay.jp/column/463

*-01.mkvのようなパターンを除外する    
pattern = r'-\d{2}\.mkv$'    
re.search(pattern, p)

> （１）match関数：re.match(pattern, string, flags=0)
> 任意文字列の“先頭”で正規表現パターンにマッチした場合、対応するマッチオブジェクトを返します。    
> （２）search関数：re.search(pattern, string, flags=0)
> 任意文字列全体を走査し、正規表現パターンがマッチする最初の場所を探し、対応する マッチオブジェクト を返します。

