# Reducing path storage in DB

I'm only just beginning the DB code - here is something I'll need...

Rather than storing relative paths in the tracks table, it should store indexes into a folders table. This parallels the Unix file system very closely. 

Rather than
./a/b/1.mp3
./a/b/2.mp3
./a/b/n.mp3

It would be:
folders:
1 | a | 0
2 | b | 1
tracks:
2 | n.mp3


