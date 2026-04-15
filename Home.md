Welcome to the Java_T1_2026 wiki!


**A. IntelliJ IDEA installieren**

Gehe auf folgende Webseite:
https://www.jetbrains.com/idea/download/?section=windows

Lade die Installationsdatei herunter und führe sie aus.

Während der Installation alle Zusatzpakete auswählen (z. B. Kotlin, Maven usw.).
→ Einfach alle Häkchen setzen.

**B. Neues Projekt anlegen**

Öffne IntelliJ IDEA und erstelle ein neues Java-Projekt mit dem Namen left_right.

Wenn nach dem JDK gefragt wird, installiere OpenJDK Version 25 oder höher.

**C. Neue Klasse anlegen**

Klicke im Projektfenster mit der rechten Maustaste auf den Ordner src.

Wähle „New → Java Class“.

Gib den gewünschten Klassennamen ein.

**D. Dependencies (Bibliotheken) laden**

Gehe zu File → Project Structure → Modules.

Öffne den Reiter Dependencies.

Klicke auf das + Symbol.

Wähle „JARs or Directories…“.

Füge die gewünschte .jar-Datei hinzu.

Klicke auf Apply und anschließend auf OK.

****E. Dependencies (Stand:25.02)****
https://repo1.maven.org/maven2/com/github/sarxos/webcam-capture/0.3.12/webcam-capture-0.3.12.jar
https://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar
https://repo1.maven.org/maven2/com/nativelibs4java/bridj/0.7.0/bridj-0.7.0.jar

****F. Libs imporieren****
import java.util.Scanner;
import com.github.sarxos.webcam.Webcam;
import javax.swing.*;
import java.awt.*;
import java.awt.image.BufferedImage;

 String name = JOptionPane.showInputDialog(frame, "Wie ist Dein Name?");
        JLabel welcomeLabel = new JLabel("Hello " + name + ", nice to meet you!");
        welcomeLabel.setFont(new Font("Arial", Font.BOLD, 16));
        frame.add(welcomeLabel);


G. Links
https://www.google.com/search?q=https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/1/pose_landmarker_heavy.task