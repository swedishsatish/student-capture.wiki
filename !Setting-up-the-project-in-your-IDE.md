# Eclipse
1. File -> Import -> Maven -> Check out Maven Projects from SCM
2. Klistra in https://github.com/student-capture/student-capture.git och finish

Om du sitter på en burk där Java8 är standard (dvs inte de flesta labbdatorerna) är du färdig nu, annars gör följande steg:

3. Högerklicka projektet, properties, java build path, libraries-fliken
4. Markera JRE Systems Library [JavaSE-1.8] (Unbound)
5. Klicka Edit, klicka i Alternate JRE och sedan välj Installed JREs
6. Klicka Add, Standard VM och bläddra sedan JRE home till /pkg/jdk/jdk1.8.0_25, sen finish
7. Klicka nu i jdk1.8.0_25 som vi la till vilket avmarkerar den gamla (borde vara typ java-7-openjdk-amd-blabla..)
8. Ok
9. Finish
10. Ok

Såja, nu för att köra:

1. Kör-knappen
2. Maven build
3. I goals-fältet, skriv spring-boot:run
4. Apply
5. Färdig, den där run-configgen går nu att använda och du kan börja hacka

# IntelliJ

1. File -> New Project from Version Control
2. Högerklicka på projektet i project explorern och välj Add Framework Support
3. Markera Maven och ok:a (den borde börja tanka spring nu)
4. File -> Project Structure, Project-fliken
5. New SDK, bläddra till /pkg/jdk/jdk1.8.0_25, ok och apply

Såja, nu run-config:

1. Run -> Edit configurations
2. Scrolla ner, markera Make och ta bort med röda minustecknet. 
3. Gröna pluset: välj Run Maven Goal
4. i Command line, skriv spring-boot:run
5. Ok, apply, färdig. Run för att köra projektet.

# Notis om java version

I projektet kör vi Java 1.8. Eftersom denna inte finns (som standard) på alla labbdatorer kan man behöva göra lite extrasaker. Börja med att köra $java -version i terminalen och verifiera om det är 1.7 eller 1.8 som standard.

Sitter du på en java7 burk och vill bygga/köra via terminalen räcker det med att i bash köra 

`export JAVA_HOME=/pkg/jdk/java8/`

för att sedan med

`mvn spring-boot:run`

bygga/köra projektet.