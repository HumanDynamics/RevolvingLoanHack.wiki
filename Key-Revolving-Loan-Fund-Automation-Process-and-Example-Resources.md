Background and survey of relevant resources involved in scoping, hacking and testing an automated revolving loan fund "in a box" prototype and pilot project. 

# Revolving Loan Fund Context 

## Fundamentals of Revolving Loan Fund

### From Business and Community Lenders of Texas

* SBA 7(a) Community Advantage Program, 
* SBA Intermediary Lending Program (ILP)
* SBA Microloan Program
* USDA Intermediary Relending Program (IRP)
* USDA Rural Microentrepreneur Assistance Program (RMAP)
* US Treasury Community Development Loan Fund (CDLF) program
[List from BCL of Texas, which participates in above and maintains a pool of lending capital to provide direct loans to small business owners]

Business and Community Lenders of Texas works with numerous community and economic development partners to provide revolving loan fund management services for their pool of lending capital for local small business owners. These services include structuring, underwriting, closing, servicing, and more.
Several local development corporations want to form a local business revolving loan fund but lack the resources to make it thrive. No need to hire on extra staff-- let our lending professionals help you with the following:

* Establish lending criteria
* Pre-screen all applicants
* Underwrite all loans
* Serve as your lending staff
* Present to loan committee
* Prepare & execute loan documents
* Conduct loan closings
* Disburse loan funds
* Service the loan portfolio
* Monitor collateral
* File reports to the EDC

Call Rosa Rios Valdez, Portfolio Manager, at 888-241-2215 to discuss how we can help grow your local capital base.

### From The Ohio State University
* http://ohioline.osu.edu/factsheet/CDFS-1569

What are the typical loan approval criteria?

Minimum Requirements
* Meets low-to-moderate income requirements
* Creation of one or more jobs
* Adequate collateral as loan security
* Demonstrates capability to implement project while repaying loan

Application Requirements
* Project cost estimates
* Business plan or description of project (Free help is available for borrowers from many sources including University Small Business Development Centers.)
* Credit history of borrower
* Personal financial statement
* Meeting with volunteer consultant to develop cash flow projections

Components of a Revolving Loan Fund Program

* Purpose of program
* Geographic area served
* Committee composition
* Loan review criteria and approval process
* Financing policies (size, rate, term, fees)
* Sample Committee Composition
* Two members appointed by the city
* Two members appointed by the county commissioners
* Economic development and/or chamber representative
* One accountant or CPA
* Two from the private sector lending community
* Three representing the low-to-moderate income population



### From Council of Development Finance Agencies

* http://www.cdfa.net/cdfa/cdfaweb.nsf/ordredirect.html?open&id=rlffactsheet.html

Starting a Revolving Loan Fund: If small businesses in a community have issues accessing conventional financing, public and/or private entities can set up a Revolving Loan Fund. Here are some basic steps for starting an RLF:

* Research existing RLF’s and compile samples of application forms, program guidelines, and other materials.
* Invite lenders and potential borrowers to participate in the design process.
* Establish the purpose of the RLF. This should include a needs assessment.
* Set the eligibility requirements for borrowers.
* Determine the allowed uses of funds as well as prohibited uses.
* Set a minimum and maximum amount for the loans.
* Decide if the loans must be matched by existing equity or other sources of funds.
* Determine the length of the loan term, which may vary based on the use of the loan. For example, the term for a loan to purchase equipment may be based on the life of the product while a loan for real estate may have a 15-year term.
* Establish an application fee, origination fee, and policies regarding closing costs. Define the default and delinquency terms.
* Decide if the interest rate will be variable or fixed and whether the rate will vary based on the project.
* Develop the loan application form. Create a short pre-application form or checklist to help borrowers determine if they are eligible.
* Set up a committee to review loan applications.
* Determine the administrative duties and staffing needs associated with the program.
* Promote the RLF and capitalize with funds from grants and individual donations.
* Provide loans and technical assistance to borrowers.

## Revolving Loan Fund Relevant Links

National Resources

EDA RLFs Make a Difference (report by NADO)
http://www.nado.org/pubs/rlf02.pdf

Establishing a Revolving Loan Fund (Ohio State University Extension)
http://ohioline.osu.edu/cd-fact/1229.html

Administering a Revolving Loan Fund (Ohio State University Extension)
http://ohioline.osu.edu/cd-fact/1230.html

State and Local Resources

State of Georgia – Downtown Development Revolving Loan Fund
http://www.dca.state.ga.us/economic/financing/programs/ddrlf.asp

MassDevelopment – Seafood Revolving Loan Fund
http://www.massdevelopment.com/financing/lg_seafood.aspx

City of Minneapolis – Two Percent Revolving Loan Fund
http://www.ci.minneapolis.mn.us/cped/docs/resource_two_percent_revolving.pdf

Erie County Industrial Development Agency - Business Development Fund
http://www.ecidany.com/loan_bdf.asp

Mississippi Development Authority – Capital Improvements Revolving Loan Fund
http://www.mississippi.org/content.aspx?url=/page/3062&

Urban Redevelopment Authority of Pittsburgh – Business Development Center (BDC) Revolving Loan Funds
http://ura.org/business_owners/loan_programs.php

St Louis Development Corporation – Revolving Loan Fund
http://stlouis.missouri.org/sldc/busdev/rlf.html

Cascadia Revolving Fund – Olympic Microloan Fund (Washington)
http://www.cascadiafund.org/programs-omf.html

Salt Lake City – Small Business Revolving Loan Fund
http://www.slcgov.com/ced/hand/smllbusness.htm


# Proof of Concept 

## Notional Processes and Components for Automated Loan Fund

The idea is to build software that will: disburse $500 worth of short term loans to to five test borrowers.. totally automated through AWS cloud service and logged on Ethereum blockchain... or that's the plan at least).   It it goes well, we hope to have something ready for a field-test of some type Caitlin can use in the DR later this winter. ...

1) With input of a few key variables about the person creating the loan fund (name/address/etc) and selection of the fund template, at a click the code will instal itself on a server at the Media Lab from an automated "Docker" image, and when it completes self-diagnostics, will:

2) Form a Delaware company (probably a non-prof of LLC) as the legal entity owning the fund using the API available from that state (and either we'll get the filing fee waived as a research project or may need to have the founder include ACH or credit card info at setup);

3) Create an account at the a US federally chartered Credit Union that will be capitalized with about $1,000 to make loan disbursals and receive loan paybacks and pay other fees/charges necessary to run the revolving loan fund (again, initial account funding may require ACH or cc info);

4) Configure PayPal and other web-friendly and widely accepted forms of payment to handle routine fees necessary for the loan fund (if a business credit card can quickly be issued to the legal entity for use to operate the loan fund, all the better but that will depend on what is possible and worth testing with the Credit Union as part of an initial Proof of Concept and what is left for testing in later version);

5) Create an AWS  account and install/configure/deploy the revolving loan fund code from yet another Docker image; 

6) Configure and integrate public-facing code generating web pages for brochure-style information, to receive loan applications by web-form; for web based communications with approved borrowers and for servicing the loans through an account management page for each borrowe to check balance and make payments; 

7) Configure and integrate back-end code for simple accounting, marketing (just a Google AdWords integration), and to make blockchain entries of key events (the contract reflecting origination of each loan, each loan payment by the borrower and each key legal notice such as loan payoff or notice of default); 

8) Configure and integrate back-end "rules-based, data-driven process code" to routing and initial analysis of loan applications, providing risk score and recommended action to the fund officer on a decision support page and handle key events like notices and account status updates accompanying final loan payment or elevating notices accompanying non-payment  (using simplified XBRL data tagging and BPML 2 workflow/approval rules) 

# Automation Context 

(from Automated Business and Legal Entity open source project)

## Other homes of parts of the project:

* https://github.com/HumanDynamics/loan-hack
* https://github.com/HumanDynamics/BlockCreditUnion
* https://github.com/HumanDynamics/LegalEntity/wiki/Notional-Architectural-Approach
* https://github.com/HumanDynamics/automatrust
* https://law.mit.edu/automated-credit-union
* http://computablelaw.org

## Conceptual sketches of automated business entities 

* **Q: What is an "Automated Legal Entity" Anyway?** 
* **A: From the Project README.md: https://github.com/LegalEntity/Machine/blob/gh-pages/README.md
* **A: From the Original DAOHub** (also happen to be legal entities and autonomous):
* https://github.com/DAOhub/framework/wiki/Lions-and-CorpBots-and-DAOs---Oh-Wow!
* https://github.com/DAOhub/framework/wiki/Potential-Success-Metrics
* https://github.com/DAOhub/framework/wiki/Further-Clarifying-Expected-Prototype-Scenarios-and-Outcomes
* **A: From the CorpBot.com Project**: (But I can't find my notes yet...stand by)

**Relevant Legal Wrappers of Distributed Networks**
* http://csrc.nist.gov/publications/drafts/nistir-7924/draft_nistir_7924.pdf
* http://idfederation.org/wp-content/uploads/2014/05/Final-Trust-Framework-20140429-web.pdf
* http://openpds.media.mit.edu/documents/System_Rules.pdf

## Potential longer term architecture resources:

Clojure/Datomic AWS/Microservices Nubank Example FI Architectural Approach:

* NuBank example modern architecture FI: https://www.youtube.com/watch?v=7lm3K8zVOdY
* See: https://clojure.org and http://www.datomic.com (http://docs.datomic.com/clojure) and http://www.datomic.com/nubanks-story.html
* Nubank architecture: http://www.thestrangeloop.com/2015/immutable-data-science-with-datomic-spark-and-kafka.html

## Automated Systems Resources:
* https://en.m.wikipedia.org/wiki/Comparison_of_business_integration_software and https://en.m.wikipedia.org/wiki/Enterprise_application_integration
* https://en.wikipedia.org/wiki/Category:Distributed_computing_architecture and https://en.wikipedia.org/wiki/Autonomic_computing and https://en.wikipedia.org/wiki/Category:Inter-process_communication 
* https://en.wikipedia.org/wiki/List_of_automation_protocols and https://en.wikipedia.org/wiki/Category:Automation
* https://en.wikipedia.org/wiki/ZeroMQ and https://en.wikipedia.org/wiki/Category:Message-oriented_middleware and https://en.wikipedia.org/wiki/Category:Enterprise_application_integration and https://en.wikipedia.org/wiki/Autonomic_networking
* https://github.com/LegalEntity/Machine/tree/gh-pages/ToScan

