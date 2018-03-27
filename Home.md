**Semi-automatic Extraction of Plants Morphological Characters from Taxonomic Descriptions Written in Spanish**

Maria Mora, José Araya
Costa Rica Institute of Technology, School of Computer Engineering

**Abstract**

Taxonomic literature keeps records of the planet's biodiversity and gives access to the knowledge needed for its sustainable management. Unfortunately, most of the taxonomic information is available in scientific publications in text format.  The amount of publications generated is very large; therefore to process it manually is a complex and very expensive activity.  The Biodiversity Heritage Library (BHL) estimates that there are more than 120 million of pages published in over 5.4 million of books since 1469, plus about 800,000 monographs and 40,000 journal titles (12,500 of these are current) [6].
 
It is necessary to develop standards and software tools to extract and integrate this knowledge into existing free and open access repositories to support science, education, and biodiversity conservation.
  
This project presents an algorithm based on computational linguistics techniques to extract structured information from morphological descriptions of plants written in Spanish. The developed algorithm is based on the work of Dr. Hong Cui from the University of Arizona and was applied to the book Trees of Costa Rica Volume III (ACRv3) [8] and to a subset of descriptions of the Manual of Plants of Costa Rica (MPCR) with very competitive results (more than 94.1% of average performance) extracting structures, characters, associating characters to structures, and processing conjunctions. The implemented tool is free software, was developed using Java,  and integrates existing technology as FreeLing [9], the Plant Ontology (PO) [10], the Ontology Term Organizer (OTO) [11], and  the Flora Mesoamericana English-Spanish Glossary [12].

Keywords:  Information Extraction, Natural Language Processing, Machine Learning, Biodiversity Informatics. 


**Project Requirements:**
* Freeling 3.1
* PostgreSQL
* Eclipse
* Ubuntu 14.04 (trusty) 

**This site includes a copy of:**
* The database structure (a PostgreSQL database backup) 
* Results of processing more that 700 morphological description (XML files) (/examples). 
* <a href="https://repositoriotec.tec.ac.cr/handle/2238/6772">Graduation Project (Master's Degree in Computer Science) Costa Rica Institute of Technology, School of Computer Engineering, 2016</a>

**How to Process a New Book?**

The Entity - Relationship Diagram
<a href="https://github.com/marimoracross/speciesMorphologicalDescription/blob/master/images/ERD.png">
<img border="0" alt="ERD" src="ERD.png" height="600"></a>  shows the database entities used by the algorithm. 

To process a new book:
1. Create a new book record (table BOOK).
2. Include a new record for each taxon description that is part of the new book (included in 1.).  Use table (TAXON_DESCRIPTION).
3. Delete all records from tables CLAUSE, CHUNK, TOKEN, BIOLOGICAL_ENTITY and CHARACTER.
4. Run the algorithm.
5. Results are included in  BIOLOGICAL_ENTITY (name of the plant parts) and CHARACTER (characters associated to each plant part). 





References:

[1]	D. Hobern, A. Apostolico, E. Arnaud, J. C. Bello, D. Canhos, G. Dubois, D. Field, E. García, A. Hardisty, J. Harrison, B. Heidorn, L. Krishtalke, E. Mata, R. Page, C. Parr, J. Price, and S. Willoughby, “Global Biodiversity Informatics Outlook: Delivering Biodiversity Knowledge in the Information Age,” 2012.

[2]	A. E. Thessen and C. S. Parr, “Knowledge Extraction and Semantic Annotation of Text from the Encyclopedia of Life,” PLoS One, vol. 9, no. 3, p. e89550, 2014.

[3]	J. La Salle, Q. Wheeler, P. Jackway, S. Winterton, D. Hobern, and D. Lovell, “Accelerating taxonomic discovery through automated character extraction,” Zootaxa, vol. 55, pp. 43–55, 2009.

[4]	A. D. Chapman, “Numbers of Living Species in Australia and the World,” Heritage, vol. 2nd, no. September, p. 84, 2009.

[5]	B. E. Hammel, Manual de plantas de Costa Rica, Volume 1. Missouri Botanical Garden Press, 2004, 2004.

[6]	C. N. C. Rinaldo, “The Biodiversity Heritage Library: an Expanding International Collaboration,” Nat. Preced., 2009.

[7]	C. S. Parr, N. Wilson, K. Schulz, P. Leary, J. Hammock, J. Rice, and R. J. Corrigan Jr., “TraitBank: Practical semantics for organism attribute data,” 2014.

[8]	N. (Author) Zamora, Q. (Author) Jiménez, L. J. (Author) Poveda A., and C. (Illustrator) Aragón, Árboles de Costa Rica vol. III (Spanish Edition). Editorial INBio, 2004.

[9]	L. Padró Cirera and E. Stanilovsky, “FreeLing 3.0: Towards Wider Multilinguality,” Int. Conf. Lang. Resour. Eval., pp. 2473–2479, 2012.

[10]	S. Avraham, C. W. Tung, K. Ilic, P. Jaiswal, E. a. Kellogg, S. Mccouch, A. Pujar, L. Reiser, S. Y. Rhee, M. M. Sachs, M. Schaeffer, L. Stein, P. Stevens, L. Vincent, F. Zapata, and D. Ware, “The Plant Ontology Database: A community resource for plant structure and developmental stages controlled vocabulary and annotations,” Nucleic Acids Res., vol. 36, pp. 449–454, 2008.

[11]	J. Macklin, R. A. Morris, and P. J. Morris, “OTO : Ontology Term Organizer,” 2012.

[12]	F. Chiang and M. Sousa, “Glosario Inglés-Español, Español-Inglés para Flora Mesoamericana.” [Online]. Available: http://www.mobot.org/MOBOT/TROPICOS/Meso/Glossary/termfr.html.

[13]	A. E. Thessen, H. Cui, and D. Mozzherin, “Applications of natural language processing in biodiversity science,” Adv. Bioinformatics, vol. 2012, 2012.

[14]	N. Madnani, “Getting started on natural language processing with Python,” Crossroads, pp. 1–16, 2007.

[15]	A. Hippisley, “Lexical Analysis,” in Handbook of Natural Language Procesing- Second Edition, 2010, pp. 31–58.

[16]	P. (University of G. Ljunglof and M. (Stockholm U. Wirén, “Syntactic Parsing,” in Handbook of Natural Language Procesing- Second Edition, 2010.

[17]	C. Goddard and Andrea C. Schalley, “Semantic Analysis,” in Handbook of Natural Language Procesing- Second Edition, I. Nitin and F. Damerau, Eds. CRC Press`, 2010, pp. 93–120.

[18]	A. Steven, Semisupervised Learning for Computational Linguisticts. Chapman & Hall/CRC, 2007.

[19]	E. Charniak and D. McDermott, Artificial Intelligence. Addison-Wesley Publishing Company, 1985.

[20]	J. Hobbs and E. Riloff, “Information Extraction,” in Handbook of Natural Language Procesing- Second Edition, Second edi., I. Nitin and F. Damerau, Eds. CRC Press`, 2010, pp. 511–526.

[21]	G. Algorithms, Introduction to Genetic Algorithms. 2008.

[22]	P. Leary, “TaxonFinder org.” [Online]. Available: http://taxonfinder.org/about.

[23]	G. Sautter, K. Böhm, and D. Agosti, “A combining approach to Find All taxon names ( FAT ) in legacy biosystematics literature,” Biodivers. Informatics, vol. 3, pp. 46–58, 2006.

[24]	GBIF, “DarwinCore Archive Spreadsheet Processor- Online tool,” GBIF Secretariat. [Online]. Available: http://www.gbif-uat.org/resource/81273.

[25]	M. Gerner, G. Nenadic, and C. M. Bergman, “LINNAEUS: a species name identification system for biomedical literature.,” BMC Bioinformatics, vol. 11, p. 85, 2010.

[26]	L. M. Akella, C. N. Norton, and H. Miller, “NetiNeti: discovery of scientific names from text using machine learning methods.,” BMC Bioinformatics, vol. 13, p. 211, 2012.

[27]	Q. Wei, P. B. Heidorn, and C. Freeland, “Name Matters: Taxonomic Name Recognition (TNR) in Biodiversity Heritage Library (BHL),” Methods, pp. 3–7, 2010.

[28]	C. Klingenberg, G. Sautter, D. Agosti, and T. Catapano, “GoldenGATE XML Markup Editor Introduction and Manual for the Generation of TaxonX-based Legacy Literature Documents using the GoldenGATE Editor,” p. 34.

[29]	H. Cunningham, D. Maynard, K. Bontcheva, and V. Tablan, “GATE: an architecture for development of robust HLT applications,” Proc. 40th Annu. Meet. Assoc. Comput. Linguist., pp. 168–175, 2002.

[30]	G. B. Curry and R. J. Connor, “Automated Extraction of Biodiversity Data from Taxonomic Descriptions,” in Biodiversity Databases Techniques, Politics, and Applications, 2007.

[31]	J. E. Araya, “Informe final - Reestructuración descripción árboles maderables de Costa Rica,” 2009.

[32]	H. Duan, Y. Hei, Z. Cui, “Heuristics based semantics annotation of biodiversity documents in Chinese,” Chinese J. Libr. Inf. Sci., 2013.

[33]	H. Cui, “CharaParser for Fine-Grained Semantic Annotation of Organism Morphological Descriptions,” J. Am. Soc. Inf. Sci. Technol., 2012.

[34]	J. P. Balhoff, W. M. Dahdul, C. R. Kothari, H. Lapp, J. G. Lundberg, P. Mabee, P. E. Midford, M. Westerfield, and T. J. Vision, “Phenex: Ontological annotation of phenotypic diversity,” PLoS One, vol. 5, no. 5, pp. 1–10, 2010.

[35]	H. Cui and M. Studies, “MARTT : A General Approach to Automatic Markup of Taxonomic Descriptions with XML,” CAIS, pp. 1–11, 2005.

[36]	M. M. Wood, L. S.J., V. Tablan, D. Maynard, and H. Cunningham, “Populating a Database from Parallel Texts using Ontology-based Information Extraction,” 2004.

[37]	A. Rocio and S. Afredo, “X-tract: Structure extraction from botanical textual descriptions,” Proc. string Process. Inf. Retr. Symp. Int. Work. Groupw., pp. 2–7, 1999.

[38]	J. Diederich, R. Fortuner, and J. Milton, “Computer-assisted data extraction from the taxonomical literature,” Department of Mathematics, University of California, Davis, 1999. [Online]. Available: https://www.math.ucdavis.edu/~milton/genisys/terminator.html. [Accessed: 19-Mar-2015].

[39]	EOL, “2013 Rubenstein Competition,” 2013. [Online]. Available: http://eol.org/info/rubenstein_2013_competition.

[40]	G. A. Norton, D. J. Patterson, and M. Schneider, “LucID : A Multimedia Educational Tool for Identification and Diagnostics,” Int. J. Innov. Sci. Math. Educ. (formerly CAL-laborate Int., 2012.

[41]	PO-Consortium, “The Plant Ontology Consortium and plant ontologies.,” Comp. Funct. Genomics, vol. 3, no. 2, pp. 137–42, 2002.

[42]	R. Jones, A. Mccallum, K. Nigam, and E. Riloff, “Bootstrapping for Text Learning Tasks,” IJCAI-99 Work. Text Min. Found. Tech. Appl., pp. 52–63, 1999.


