git config --global user.email ""
git config --global user.name ""
git config --list


# ini dilakukan hanya sekali
git init

# ini dilakukan berkali-kali untuk save file kemudian di upload

(save)
git add readme.md  <--- ini repot

git add . <--- cara gampang
git commit -m "add readme.md"

# ini akan dipakai untuk melihat ada yg berubah
git status

# ini akan dipakai untuk melihat udah simpen apa aja
git log

# semisal ada yg salah massage commit
git commit -m "message baru" --amend

# untuk menggiring atau mengupload kodenya 
git push -u origin main

# untuk mengcopy file dari github
git clone (hasil copy paste url dari github)

# untuk menarik file dari github
git pull

git branch

git checkout -b fitur-baru

# pindah ke branch
git checkout main