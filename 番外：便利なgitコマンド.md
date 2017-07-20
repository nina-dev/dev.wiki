**▼リポジトリからディレクトリを削除**

```html:sample
git rm -r hoge/  
git rm -r --cached hoge/
```  
前者だとディレクトリ自体も消える。  
後者だとディレクトリは残った上で、インデックスからのみ削除。
