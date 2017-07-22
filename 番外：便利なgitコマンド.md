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
