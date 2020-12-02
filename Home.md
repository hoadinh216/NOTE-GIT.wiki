1. Khởi tạo git: **git init**
2. Commit: **git commit -m `noi dung`
3. Tạo nhánh mới: git checkout -b branch_name
4. Tạo repository trên github
Dùng cmd để add remote: git remote add origin https://github.com/user/repo.git
5. Git push origin master 
## FIX LỖI
1. **Cannot merge binary file: path/to/file.suo**
**git checkout** accepts a **--ours** or **--theirs** option for cases like this. So if you have a merge conflict, and you know you just want the file from the branch you are merging, you can do:

`$ git checkout --theirs -- path/to/conflicted-file.txt`
to use that version of the file. Likewise, if you know you want your version (not the one being merged in) you can use

`$ git checkout --ours -- path/to/conflicted-file.txt`
