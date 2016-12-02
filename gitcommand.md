#git diff
git diff commitd1 commitid2:filename

回滚文件文件都某一个特定的版本
查看文件的两个版本信息：

git log -v path/filename | more
//这里可以显示文件的不同提交版本的commitid信息

回退到某个历史版本的状态，其中索引信息被清楚，本地工作空间所有的修改内容还继续保留

git revert --mixed commitid

//如果是回滚整个版本库到某一个提交的历史版本状态，而非某个文件的情况，可以使用指令git revert --hard commitid 这里的 --hard参数表示索引和内容都回滚到提交前的状态。

对文件执行回滚

rm path/filename
git checkout path/filename
//这样在本地工作拷贝的指定文件就回滚到了历史的某个版本

对本地仓库进行提交，让回滚生效

git add -a

git commit -m "rollback single file" 

//让除指定文件外的其他所有变更都生效，然后提交

git show --name-only 查看修改的文件名


参考资料

http://blog.csdn.net/happylaoxu/article/details/45442759
