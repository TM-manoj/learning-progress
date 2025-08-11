to push branches from loacl to cnetral  usinf ssh key 
Quick Setup Recap
Generate or confirm SSH kry
1.ssh-keygen -t ed25519 -C "your_email@example.com"

to get ssh key in linux 
cat ~/.ssh/id_ed25519.pub.
Add the public key (~/.ssh/id_ed25519.pub) to GitHub under Settings → SSH and GPG keys.
Reddit

Change your Git remote:
git remote set-url origin git@github.com:TM-manoj/learning-progress.git
Verify and test with a push or fetch.
