_*[Back Home](https://github.com/bluefalconjun/bluefalconjun.github.io/wiki/Home)*_
***  
_**~/.gitconfig**_  

    [color]
        ui = auto
    [user]
        name = $name
        email = $email
    [core]
        editor = vim
    [alias]
        co = checkout
        st = status
        br = branch
        ci = commit
        lg = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit 
    [credential]
        helper = cache --timeout=3600000 //this is for github to record your username/pwd
    [commit]
        template = $path/.git_cltemp


_**useful cmd**_  

    git clone $url --mirror: mirror remote.
    git co -t origin/master: trace remote master in local
    git reset [$commit] --hard/--soft: reset to [$commit] hard/soft.
    git co [$commit] [$file]: checkout file to commit.
    git br -r: check remote branch.
    git br -d $brname: delete local branch.
    git remote add $remotename $url: add another remote.
    git push origin :$brname: delete remote branch.

***  
_*[Back Home](https://github.com/bluefalconjun/bluefalconjun.github.io/wiki/Home)*_