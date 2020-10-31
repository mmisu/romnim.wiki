# Roluri 
Rol	                     Abreviere	
* Administrator grup       	ADG       	
* Agent                    	AGT       	
* Logistica              	LOG       	
* Facturist                	FCT       	
* Magazioner               	MAG       	
* Sef Departament               GST       	      	
* Supervizor               	ADM       	
* Utilizator               	USR
* Achizitii               	ACH
  Cerere de pret pentru produsele de tip PCS
  Depasire stoc minim
* Receptie               	RCP
* Vanzare Magazin               VMG
* Contabilitate                 ACC
  Pot modifica cantitati din CMD

* Alerte Agent
* Aprobari de preturi de vanzare de la 

* Statusul comenzilor
1. Inregistrata
2. Procesata - Alerta pentru facturare
3. Facturata 
4. Incarcata
5. Livrata
6. Returnata total
6. Returanat Partial
7. Inchisa

Statusul NCA-urilor



* Info -- Produs echivalent sau atasate (componenta)
* Info -- Stoc minim
* Afisare doar pretul de vanzare, nu si pretul de stoc
* Agentul propune pret oferta pt produsele care nu sunt pe stoc (cu text aferent)
  cei de la achizitii confirma sau modofica pret oferta
* Gestiune de defecte , gestiune de tranzit, gestiune de diferente plus, gestiune diferente minus 
* Verificare NCA-uri si validarea lor de catre Achizitii 
* Pozitiile NCA-urilor se pot anula prin alt document APD - Anulare pozitii document NCA

* In nomeprod se trece grupa gama cu categoriile gama curenta, pcs, eol 
* Fluxul de livrare a comenzilor
1. Se pregateste pentru livrare pe baza de Aviz De Insotire aferent facturii
2. Se listeaza cod de bare aferent facturii
3. Se accepta incarcarea de catre sofer




  
 
    	


## Agent                    	AGT    
* Introducere comanda
* Exista preturi P1,P2 si intre ele
* Deblocare nivel pentru P3,P4,P5 pentru produs/comanda 
* Afisare istoric pret pe butonul de P.U., ultimele 5 preturi de comanda
* La terminare pozitie validare suma creditata, fara BO sau CEC
* La terminare document sa-l invalideza ( COMANDA VALIDA='NU')
* Jurnal de atentionari zilnice si aprobari (APB)
* Solicitare produs nou ( nu exista in nomenclator - (SPN) )
* Documentul este preluat de un user de la Achizitii
* Documente de stornare FDC --> AVizStorno (AVS) --> Factura Vanzare Storno (FVS)
* Documente Garantii ACF-Aiz Garantie catre Furnizor (Factura)
* Documente Garantii ADF-Aiz Intrare Garantie de la furnizor Furnizor ( Factura)




* Seriile documentelor vor avea initialele userilor  si plajele de numere
* PLAJA CHITANTA=SA0001-9999
* Plata facturi in ordinea vechimii FIFO

* OFR - Oferta cu detalii depre stoc si cu termene de aprov/grupe


*  ALERTA Atentionari STOC MINIM / 

* Notificari scadente

* Agentul introduce Contracte /termen de plata / limita credit / pe grupe/ forma de plata
* Obligativitatea de vanzare la UM2
* Ofertare cu specificatii de pret si de stoc. --> CMD --> NCA --> SCD --> FCD
* articol.coda se va depune locatia din nomeprod de la grupa locatie
* stoc.seriaprod = lot+articol.coda+document.part_dator
* Scanner pentru receptie








