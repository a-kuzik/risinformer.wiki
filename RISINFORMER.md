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

Don't worry, the setup.py just will make two files only, ```config.yaml``` and ```prefixes.json``` :-)

![setup_py](https://user-images.githubusercontent.com/68299661/87814444-6e410700-c86c-11ea-8332-99f4c69f21d9.png)

Sorry for private ASNs in example, I wouldn't like to link this project with my current company where I'm working now...

4. In the next step you should correct the ```config.yaml``` file with adding information for sending notification to slack or telegram channel (the both is possible):

Here is some example:

![config_1](https://user-images.githubusercontent.com/68299661/87816389-e3faa200-c86f-11ea-85f5-3290c9cd9d67.png)

5. In additional you should check that the ```prefixes.json``` file was created:

```ls -l /opt/risinformer/ | grep prefixes```

6. All right. Now you can run the main script:

```sudo python3 risinformer.py```

, and if the options ```debug``` has ```True``` state, you can see the output on your terminal:

![stdout](https://user-images.githubusercontent.com/68299661/87820388-abaa9200-c876-11ea-80ef-3dfb16bf9b3f.png)

Also now you can receive the notification in telegram and slack:

![telegram](https://user-images.githubusercontent.com/68299661/87822156-a7cc3f00-c879-11ea-9dba-d90eaaef8aec.png)

![slack](https://user-images.githubusercontent.com/68299661/87822070-89664380-c879-11ea-86fb-631be4affcc9.png)

7. Next, you can use the serialized data that send to your collector for visualizing, for example in ELK:

![risinformerELK](https://user-images.githubusercontent.com/68299661/87822527-49ec2700-c87a-11ea-8b86-e275b2fead12.png)  