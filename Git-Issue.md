feature d909712b80cb9e3f920a1b7a8b9b953c6681980a   
8月9号3：30

dev  7356b88b00345435c115c5d6a9719e7873c73cbb



问题重现步骤：

1.checkout仓库

git clone git@20.26.25.47:center/cust-center.git cust-center

2.获取远程仓库featuer-201608分支和dev分支到本地对应的分支

git checkout 


查看某一时间段内的提交记录：

git log --pretty=oneline --since="2016-7-1" --before="2016-8-9" --color

git log --until="2016-7-1" --before="2016-8-9"  --color  --dirstat=files,10,cumulative

git log --pretty=format:"%h %an %ae %ad %s %f %b %n" --since="2016-7-1" --before="2016-8-9" --color


如果我们只想输出hash.

git log --pretty=format:"%h" 
git用各种placeholder来决定各种显示内容： 
下面内容来自这里

%H: commit hash
%h: 缩短的commit hash
%T: tree hash
%t: 缩短的 tree hash
%P: parent hashes
%p: 缩短的 parent hashes
%an: 作者名字
%aN: mailmap的作者名字 (.mailmap对应，详情参照git-shortlog(1)或者git-blame(1))
%ae: 作者邮箱
%aE: 作者邮箱 (.mailmap对应，详情参照git-shortlog(1)或者git-blame(1))
%ad: 日期 (--date= 制定的格式)
%aD: 日期, RFC2822格式
%ar: 日期, 相对格式(1 day ago)
%at: 日期, UNIX timestamp
%ai: 日期, ISO 8601 格式
%cn: 提交者名字
%cN: 提交者名字 (.mailmap对应，详情参照git-shortlog(1)或者git-blame(1))
%ce: 提交者 email
%cE: 提交者 email (.mailmap对应，详情参照git-shortlog(1)或者git-blame(1))
%cd: 提交日期 (--date= 制定的格式)
%cD: 提交日期, RFC2822格式
%cr: 提交日期, 相对格式(1 day ago)
%ct: 提交日期, UNIX timestamp
%ci: 提交日期, ISO 8601 格式
%d: ref名称
%e: encoding
%s: commit信息标题
%f: sanitized subject line, suitable for a filename
%b: commit信息内容
%N: commit notes
%gD: reflog selector, e.g., refs/stash@{1}
%gd: shortened reflog selector, e.g., stash@{1}
%gs: reflog subject
%Cred: 切换到红色
%Cgreen: 切换到绿色
%Cblue: 切换到蓝色
%Creset: 重设颜色
%C(...): 制定颜色, as described in color.branch.* config option
%m: left, right or boundary mark
%n: 换行
%%: a raw %
%x00: print a byte from a hex code
%w([[,[,]]]): switch line wrapping, like the -w option of git-shortlog(1).