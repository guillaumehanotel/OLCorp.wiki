Installation Java :

	Installer le jdk
	copier le chemin vers le jdk :
		C:\Program Files\Java\jdk1.8.0_161

	Ce PC > Propriétés > Paramètres de systèmes avancés > Variables d'environnement

	Nouvelle > JAVA_HOME / C:\Program Files\Java\jdk1.8.0_161
	Path > Modifier > Nouveau > %JAVA_HOME%\bin

	(Pour tester dans un terminal)
	javac -version
	java -version