## 1. Installation du JDK 8 :

	installer l'exécutable du jdk Windows_x64, téléchargé préalablement sur : http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

	copier le chemin vers le jdk :
	C:\Program Files\Java\jdk1.8.0_161

	Ce PC > Propriétés > Paramètres de systèmes avancés > Variables d'environnement

	Nouvelle > JAVA_HOME / C:\Program Files\Java\jdk1.8.0_161
	Path > Modifier > Nouveau > %JAVA_HOME%\bin

	Pour tester dans un terminal :  
 
	javac -version
	java -version


## 2. Installation de Apache Tomcat 9

	Télécharger Apache Tomcat 9 via sur : https://tomcat.apache.org/download-90.cgi

	Lors de l'installation, sélectionnez "Full Install"

	Précisez le chemin vers le JRE : C:\Program Files\Java\jdk1.8.0_161\jre
