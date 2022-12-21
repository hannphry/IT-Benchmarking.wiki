

# Process mining on the loan application process of a Dutch Financial Institute 
Seite 1:
- Financial institutes experience increased competition from Financial Technology Firms (FinTechs)
- Resist the new competitors with enhanced customer experience
    - Streamline the loan process
- Two of the six pillars of customer experience can be influenced through process mining: Time and Effort

Seite 2:
- Give insight in the loan application process
- objective: Improving customer experience
- Throughput times:
    - Time to process: 22 days
    - Half of the time is spent waiting on input from the customer

Seite 3:
- It might help applications to contact the customer
- A loan is more likely to be granted if the bank has to call the customer t request additional files
- 1/3 of each customer requests another offer
- Aims: 
    - Explain exactly what is needed
        - Not fully clear what documentation is needed by the customer

Seite 4:
    - Explain exactly what is needed
        - Instructions are better explained
    - Effectively manage delays
        - Inform customer in case of delays
        - Send update to the customer
    - Offer alternative solutions
        - Customer appreciates additional offers
    - Inform customer about issues
    - Latest efficient technology
        - Avoid call overload => use different platforms and technologies (mail, online channel)

Seite 5:
- Credit score has a significant impact
    - More competition for high-credit customers
- A dutch financial institute is looking for new insights in its loan application process

Seite 6:
￼
![The case identifier is](https://user-images.githubusercontent.com/50337362/206270920-14bc24be-b5a7-41c1-bd37-5e2ff0cd04a0.png)


Seite 7:
- Datasets can be used for descriptive and exploratory analysis or predictive analysis
- Each application should go through a number of states
- There is an expected path for each application
- Multiple paths are possible
    - Submit physically

Seite 8:
    - Submit online
- The possible outcomes
    - Pending (customer selects)
    - Cancelled (customer refuses)
    - Denied (bank considers application to be not suitable)
- Process owner wants overview
    - Which parts of the process are handled by the client and the bank
    - Which parts are more likely to result in a successful outcome

Seite 9:
- Visualise the dataset in PowerBI
- Combining it with process mining results from Disco and ProM
- First load data into ProM 6 to transform .xes into .csv
- Load .csv into SQL database for transformations and calculations

Seite 10:
- Build a PowerBI report with multiple views
- KIP: average lead time is 22 days to finish an application

Seite 11:
- Biggest part is for car loans
    - Application is handled slightly faster
    - Part of the smaller loans
- Debt restructuring and debt home loans take longest to process
    - Only 3% of cases
- 55% of all applications are resulting in the granting of a loan

Seite 13:
- Process mining techniques for process discovery and evaluation of process performance
    - Use of Disco and ProM

# A Hybrid Process Mining Approach for Business Processes in Financial Organizations:
Seite 244: 
- Valuable insights for improving organisational business processes
- Large volumes and variety of data are produced at extremely large speeds
    - Data science has gained attention

Seite 245:
- Business process
    - Sequence of logical activities
    - Executed towards process-oriented objects (invoice, purchase order)
- examples: 
    - Loan assignment process
    - Routing business of a retailer
    - Ordering processing of a factory
- Correct execution of business process is central to organisational success

Seite 246:
- Banks are in the middle of many financial operations
- Banks use large scale distributed information systems
    - Produce large amounts of transactional data (event logs)
- Due to transactional data of operations results are stored in relational database management systems
    - RDBMSs have limits processing large amounts of data
        - Volume, velocity, variety

Seite 247:
- In-house software system to cover multi-channels
    - Mobile banking, internet banking, branch banking (i.e. traditional banking), API banking
- Workflow machine
    - State-machine diagram
￼
![Fig  1  Sample Workflow Design in BOA Workflow Engine](https://user-images.githubusercontent.com/50337362/206270847-03091596-ff76-4c1f-8185-c19ad90f452f.png)

- Data preparation:
    - Create new table: gather all relevant data

Seite 248:
- Apache Sqoop: Copy data
- Hadoop distributed file system
- Apache Hive (NO-SQL) works on top of HDFS
￼
![Apache Hive](https://user-images.githubusercontent.com/50337362/206270820-bdc1a524-73b1-41f0-847a-5a0ee723998a.png)

- Data grouping:
    - Partition event date based on State duration, working duration and number of instances

Seite 249:
- Data grouping: 
    - State duration: calculate total state duration
    - Working duration: time the system user spent by working in a specific state
    - Number of instances: how many times each user performed work in a specific state
- Data filtering:
    - Leave out outlier data
    - Help with big data processing framework Apache Spark

Seite 250:
￼
![3  DATA FILTERING](https://user-images.githubusercontent.com/50337362/206270803-4cd9c015-528e-427e-aa09-77292362578d.png)

- Variance and Regression analysis:
    - How far individual system users perform differently
    - Identifying bottlenecks
    - Which system contributed the most bottlenecks
    - technique: one way analysis of variance
    - Do the values in the fields have a linear relationship with time?
- Project results:
    - One process triggers another and so on in financial business processes
    - Big picture to visualise the dependencies
        - Spaghetti View (in process mining terminology)
        - Power BI plugin

Seite 251:
￼
![BI Fig  5  Illustration of the Power BI Process Report Example - Spagetti View](https://user-images.githubusercontent.com/50337362/206270730-512fedf5-d09f-40e5-a499-04f9e7132faa.png)

- Lasagna view:
    - Show percentage of instances that use particular activity on the process design
    - Improvement suggestions
￼
![Pasted Graphic 8](https://user-images.githubusercontent.com/50337362/206270704-79e3472d-48f6-44f2-af46-67cdc03bbcd3.png)

    - Set up alert mechanism

Seite 252:
- Process mining is not a mature area
    - Methods to use?
    - Proposal Mechanism?
- Process discovery from event logs
- There is not much to detect specific problems at resource, product level


# Process Mining for Financial Auditing - Process mining handbook 
[Quelle](https://ieeexplore.ieee.org/document/7277120)
- The International Standard for Auditing (ISA)
    - Geschäftsprozesse und verbundene Informationssysteme müssen durch den Auditor verstanden werden:
    - "The auditor shall obtain an understanding of the information system, including the related business processes, relevant to financial reporting"
- Er muss also das "Große-Ganze" verstehen, aber nicht wissen wie jeder minimale Prozessschritt funktioniert
- Aber selbst das Verstehen von Geschäftsprozessen wird durch zunehmende Komplexität und Datenvielfalt immer schwieriger
- Alte Methoden - Ineffektiv: Interviews, Einsicht in ausgewählte Dokumente/Akten
    - Interview-Partner haben auch keinen Überblick mehr über gesamten Prozess
    - Stichproben für gesamte (riesige) Datenmenge wirklich aussagekräftig?
- Methoden ungleich: Hoch-automatisierte Geschäftsprozesse werden manuell und händisch geprüft?
- Heutige Softwarelösungen dafür (CAAT = Computer Assisted Audit Tools) nutzen hauptsächlich Eingabedaten und eine kleine Menge gespeichert Daten - Die gespeicherten Transaktionsdaten (Big Data) werden gar nicht beachtet
- Die Richtigkeit der ermittelten Datenmodelle ist besonders wichtig
    - Dazu werden z.B. Daten mit ihrer Wichtigkeit "verrechnet" und aufgewogen
- Standard-Mining-Algorithmen: geordnete Ereignisse werden mit Auslösern/Fällen in Verbindung gesetzt
    - Finanztransaktionsdaten aus ERP Systemen können dafür nicht genutzt werden und müssten für die Analyse vorbereitet werden - das widerspricht dem Process-Mining Ansatz
- ... da gibt es auch nen coolen Algorithmus, vielleicht mal angucken ...

# Auditing 2.0: Using Process Mining to Support Tomorrows's Auditor:
[Quelle](https://www.researchgate.net/publication/224122373_Auditing_20_Using_Process_Mining_to_Support_Tomorrow's_Auditor)

# Information and Software Technologies - Financial Process Mining Characteristics  (P. 209 - 219)
Seite 209:
- Financial data analysis
- Many organisations face challenges by processing a quantity of financial data => too much data to be analysed
- Analyse financial data by process mining techniques
- Financial data analysis help evaluate organisation’s performance
    - Identify trends
    - Challenging process
- Main data sources:
    - Financial statements
    - Balance sheets
    - Annual reports
    - General ledger
- Process mining as a bridge between process-centric approaches and data-centric approaches
    - Data mining and machine learning
- Difficult to distinguish between process mining and business process intelligence
    - BPI is business intelligence with attention to process

Seite 210:
- Process mining:
    - Analysis of historical data of process implementation
        - In the form of event logs
    - Quite fresh to the financial and accounting literature
- Analysis of business processes by using different data mining methods on event data
- Process cube
    - Multidimensional space to specify process models and event logs
    - Events and process models are organised using different dimensions
    - Similar to an OLAP cube
- Type of financial data: general ledger (Hauptbuch)
- Research process:
    - Data quality evaluation
    - Data preparation
        - Data must be transformed into a more convenient structure
    - Analysis of prepared data
        - Process mining algorithms
    - Results are presented to the user: financial analyst

Seite 211:
- A financial data analysis system provides new capabilities
- Financial process mining tasks often have differences to traditional process mining
- Drawing up process maps can bring a clear Unterstanding of the tasks in the finance department

Seite 213:
￼
![Financial Process](https://user-images.githubusercontent.com/50337362/206270611-335e5808-20ea-48eb-acaa-e1ea8bdd1ced.png)

￼
![horizontal dimension - event class, diagonal dimension - time stamp](https://user-images.githubusercontent.com/50337362/206270579-759925a1-332f-4070-8bc0-26207432898d.png)


Seite 216:
- Step 1: Mapping of finance data space to dimension
    - Select financial data space dimension that correspond to the financial process cube dimension
        - Case type dimension: financial statement category
        - Event class dimension: document type
        - Time window dimension: financial period
- Step 2: specification / visualisation of finance process cube
- Step 3: specification of finance process cube
    - ProcessCube = { Case Type (a1 = FS Category; a5 = Section); Event class (b3 = DocType); Time Window (t1 = financial year) }
- Step 4: specification of process mining project
    - Dimension FS Category: CaseID
    - Dimension Document Type: Activity ID
    - Dimension Time Window: Timestamp

Seite 217:
￼
- Step 5: specification of constraints for case type
        - Financial process rules
        - Distinguish between permissible and non-permissible transactions

![source document and](https://user-images.githubusercontent.com/50337362/206270545-da2c8a9e-3605-4315-8d92-95f6389c9d23.png)


Seite 218:
- Rules are based on expert knowledge 
- Specified using IF and THEN expressions
- Step 6: specification of constraints for activity type
    - Based on expert knowledge
- Step 7: Execution of process mining
    - Results: 
        - discovered process model as graph (process map)
        - Process model parameters (static data)

![Fig  7  An example of discovered process model](https://user-images.githubusercontent.com/50337362/206270504-9019d4dd-1c4a-43a2-83d8-647c4701058e.png)
￼

Seite 219:
- Minimum data requirements: 
    - Activity name
    - Unique case id
    - Timestamp


# Weitere Interessante Quellen
- Z.B. interne Recherchen von der d.velop AG
https://www.celonis.com/blog/introducing-ultimate-guide/
https://www2.deloitte.com/de/de/pages/finance/articles/global-process-mining-survey-2021.html