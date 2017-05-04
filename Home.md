Welcome to the linguistic-tools-for-weblicht wiki!
# How to run it
1) Clone the project
After cloning you see two distinct projects: Tokenizer-Base and Tokenizer-Base-Service
The first one is a Java porting of https://github.com/opener-project/tokenizer-base, the second is the integration of such tokenizer into the WebLicht environment
2) Open the Tokenizer-Base-Service with an IDE (Used Netbeans 8.x) and clean and build with dependencies (This is important for telling the project to include all the dependencies required by maven). You might need to check the targets in the pom.xml file to verify if everything is fine. For example, since the project is derived from a weblicht maven archetipe, it contains a rpm target which might fail if you don't have rpmbuild (on ubuntu). But don't mind, the integration will work.
3) Go to <PATH>/Tokenizer-Base-Service/target 
4) execute java -jar Tokenizer-Base-Service-1.0-SNAPSHOT.jar server
This opens a 8080 connection with the embedded jetty server (so please stop tomcat for a while..)
5) Go to localhost:8080 to have the documentation (which is reported below)


Offered Services

CNR-ILC provides three sets of distinct web services to perform tokenization on texts in the following languages: it, fr, de, en, es, nl. The application arises an Unsupported language exception if the language provided is not on the list.

The services are essentially the same, but, according with the endpoints, valid TCF, KAF or tabbed files can be produced. The service that produces TCF can read fromm both a plain text or a valid TCF document. The mimetype is set accordingly. .

This page explains how to use the offered services.

The endpoints are the following:

    wl/tokenizer/plain (use it to tokenize plain texts and produce a TCF valid document)
    wl/tokenizer/tcf (use it to tokenize TCF document and produce a TCF valid document)
    kaf/tokenizer/plain (use it to tokenize plain texts and produce a KAF valid document)
    tab/tokenizer/plain (use it to tokenize TCF document and produce a tabbed document)

The language is provided as a parameter:

    wl/tokenizer/plain?lang=XX
    wl/tokenizer/tcf?lang=XX
    kaf/tokenizer/plain?lang=XX
    tab/tokenizer/plain?lang=XX

You can test the service endpoints using curl or wget as follows:

    Send the input file to the endpoints for processing:
    With curl:
    curl -H 'content-type: text/plain' --data-binary @plain-file.txt -X POST http://localhost:8080/wl/tokenizer/plain?lang=it
    curl -H 'content-type: text/tcf+xml' --data-binary @tcf-file.txt -X POST http://localhost:8080/wl/tokenizer/tcf?lang=it
    curl -H 'content-type: text/plain' --data-binary @plain-file.txt -X POST http://localhost:8080/kaf/tokenizer/plain?lang=it
    curl -H 'content-type: text/plain' --data-binary @plain-file.txt -X POST http://localhost:8080/tab/tokenizer/plain?lang=it
    Or wget:
    wget --post-file=plain-file.txt --header='Content-Type: text/plain' http://localhost:8080/wl/tokenizer/plain?lang=it
    wget --post-file=tcf-file.txt --header='Content-Type: text/tcf+xml' http://localhost:8080/wl/tokenizer/tcf?lang=it
    wget --post-file=plain-file.txt --header='Content-Type: text/plain' http://localhost:8080/kaf/tokenizer/plain?lang=it
    wget --post-file=plain-file.txt --header='Content-Type: text/plain' http://localhost:8080/tab/tokenizer/plain?lang=it

 

 
As for plain text you can use

 Mi chiamo Riccardo. Abito a Roma

As for TCF text you can use

<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="http://de.clarin.eu/images/weblicht-tutorials/resources/tcf-04/schemas/latest/d-spin_0_4.rnc" type="application/relax-ng-compact-syntax"?>
    <D-Spin xmlns="http://www.dspin.de/data" version="0.4">
        <md:MetaData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:cmd="http://www.clarin.eu/cmd/" 
            xmlns:md="http://www.dspin.de/data/metadata" 
            xsi:schemaLocation="http://www.clarin.eu/cmd/ http://catalog.clarin.eu/ds/ComponentRegistry/rest/registry/profiles/clarin.eu:cr1:p_1320657629623/xsd">
        </md:MetaData>
            <tc:TextCorpus xmlns:tc="http://www.dspin.de/data/textcorpus" lang="it">
                <tc:text>
                    Mi chiamo Alfredo. Abito a Roma.
                </tc:text>
            </tc:TextCorpus>
    </D-Spin>
    