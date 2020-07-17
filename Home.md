**RIPE RIS Informer**

* About
This small project is not a new idea. Unlike the [bgpalerter](https://github.com/nttgin/BGPalerter), that is written in JavaScript, it contains a few Python scripts for parsing the stream from [RIPE Routing Information Service Live](https://ris-live.ripe.net/), detecting the BGP route leaks, hijacks, updates with wrong origin, all BGP updates and withdrawals messages, and also sending serialized data to collector for visualizing, send notifications to email, slack or telegram.

* Installation
This process is very easy. You just need to run the setup.py script and answer for all questions. More detailed examples are below.
1. Create the directory on your host for installing all scripts:

```cd /opt/```

2. Download scripts from repository:

```sudo git clone https://github.com/a-kuzik/risinformer.git```

3. Run ```setup.py``` script:

```cd risinformer/```

```sudo python3 setup.py```


![setup_py](https://user-images.githubusercontent.com/68299661/87784154-6ff3d600-c83e-11ea-9d73-7418d0581a2f.png)