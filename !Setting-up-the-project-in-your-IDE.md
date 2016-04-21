content coming soon™

# Eclipse
1. File -> Import -> Maven -> Check out Maven Projects from SCM
2. Klistra in https://github.com/student-capture/student-capture.git och finish

Om du sitter på en burk där Java8 är standard (dvs inte labbdatorerna) är du färdig nu, annars gör följande steg:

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
5. Färdig, den där run-configgen går nu att använda