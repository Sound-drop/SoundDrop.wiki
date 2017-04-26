```java 
git filter-branch --index-filter \ 'git rm --cached --ignore-unmatch *.png'  --tag-name-filter cat -- --all
```