# Corpora

Information on the corpora we have gathered so far.

[CANOLA](Corpora-Canola) (EN) (*)

[Fiasco](Corpora-Fiasco) (EN) (*)

[Kappa](Corpora-Kappa) (IT) 

[Iota](Corpora-Iota) (IT) 

[Theta](Corpora-Theta) (IT)

[Chungkuo](Corpora-Chungkuo) (ZH)

[Kostyonik](Corpora-Kostyonik) (RU)

[Mhothair](Corpora-Mhothair) (en-IE)

[Figures about the corpora](https://krdwrd.org/pages/bin/allstat)

## Use Annotated Material

to get an impression of the results try:
```
$ paste -d'\t' /tmp/grab.gold  /tmp/grab.txt
```

('paste' aligns two files as columns where -d is the delimiter between them;
here: a tabulator character)
this will give you a side-by-side view of the assigned tags and the text-nodes
(where text that is spread over more than one text node - e.g. because it is
interrupted by a link - will be repeated over so many lines as nodes are
covered...)

Filter for non-spam text (and get rid of duplicate lines):
```
$ paste -d'\t' /tmp/grab.gold  /tmp/grab.txt | awk '/^[23]+\t/' | cut -f 2- | uniq
```

(the 'awk' filters for the tags - all but !#1 - and is more portable than grep would be... 'cut' will get rid of the first column and 'uniq' will get rid of successive identical lines.)

Iota pre-processing - getting the files:
```
$ for (( i=1127; i <= 1146; i++ )); do echo $i; xulrunner-1.9.1 application.ini -pipe https://krdwrd.org/pages/bin/subm/${i}/81 -out /tmp/iota-${i}; done
```

...to get all files (Ioat ids are 1127-1146 and your userId is 81.)

Iota text processing - getting the text:
```
$ for i in /tmp/iota-*.gold; do paste -d'\t' ${i} /tmp/$(basename ${i} .gold).txt | awk '/^[23]+\t/' | cut -f 2- | uniq > /tmp/$(basename ${i} .gold).kepa && echo $(basename ${i} .gold).kepa; done
```
