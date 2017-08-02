**▼リポジトリからディレクトリを削除**

```html:sample
git rm -r hoge/  
git rm -r --cached hoge/
```  
前者だとディレクトリ自体も消える。  
後者だとディレクトリは残った上で、インデックスからのみ削除。  

**▼管理しているファイルのリネーム**

```html:sample
git mv a.txt new_a.txt
```  
前者が変更前のファイル名。  
後者が変更前のファイル名。  


**▼直前のコミットの内容を現在のステージング内容と結合して上書き**

```html:sample
git commit –amend
```  
(共有リポジトリにプッシュしたものについては行わないようにする)  


**▼コミットした内容をなかったことにしたい（打ち消したい）時**  

コミット済みだけれど push はしてない場合は「git reset」  
指定したコミットを取り消して過去の状態に戻る
```html:sample
git reset HEAD  <commit>
```   

コミットも push もしてある場合は「git revert」  
指定したコミットを元に戻して新しいコミットにする
```html:sample
git revert <commit>
```  

**▼excludeファイルにローカル環境だけ無視したいファイルを登録**  

http://tbpgr.hatenablog.com/entry/20130610/1370873259


