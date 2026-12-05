<div align="center">

<img src="./banner.svg" alt="Aftab Hussain - ERP and POS software for real businesses" width="100%" />

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=aftabhussainshar&label=Profile%20Views&color=2BC997&style=for-the-badge&labelColor=0d1117)
![Location](https://img.shields.io/badge/Sukkur%2C%20Pakistan-0d1117?style=for-the-badge&logo=googlemaps&logoColor=2BC997)
![Status](https://img.shields.io/badge/Open%20for%20Projects-2BC997?style=for-the-badge&logoColor=0d1117)

### Web Developer  |  Python Specialist  |  Data Analyst

**200+ projects built for local clients. Software that saves time, cuts errors and grows with the business.**

</div>

---

## About

I build SaaS business software: POS, ERP, HIMS, CRM, inventory and reporting. Over 3 years I have delivered **200+ projects for local clients** across retail, restaurants, salons, healthcare, education and government. Every product is built to be **fast, clean and easy to use**, so a shop owner, cashier or manager can learn it in minutes and run their business on it every day.

<div align="center">

| 200+ | 4+ | 7 | 2000+ |
|:---:|:---:|:---:|:---:|
| Projects delivered to local clients | Years of professional experience | Products on one SaaS platform | Reports per module in Excel, PDF and print |

</div>

---

## The Platform

One SaaS platform, seven ready-to-run products. Each product is built from connected modules, so a sale updates stock, accounts and reports instantly. **Every module ships with 2000+ reports in Excel, PDF and print formats.**

```mermaid
graph LR
    ROOT((SaaS<br/>Platform))

    subgraph CIS["1. Cable Management"]
        cH{{Cable Management}}
        cPkg[Packages and Subscribers]
        cDlr[Dealers]
        cRec[Recovery Officers]
        cBill[Bills and Collections]
        cMsg[SMS Messages]
        cCmp[Complaints]
        cExp[Expense]
        cHrm[HRM and Payroll]
        cRep[Reports]
        cH --- cPkg
        cH --- cDlr
        cH --- cRec
        cH --- cBill
        cH --- cMsg
        cH --- cCmp
        cH --- cExp
        cH --- cHrm
        cH --- cRep
        cPkg --- cBill
        cDlr --- cPkg
        cRec --- cBill
        cMsg --- cBill
        cCmp --- cRec
        cHrm --- cExp
        cBill --- cRep
    end

    subgraph RMS["2. Restaurant Management"]
        rH{{RMS}}
        rDash[Shift and Counter Dashboards]
        rCat[Menu and Catalog]
        rSale[Sales and POS]
        rQr[Self Order QR]
        rPur[Purchases]
        rProd[Recipes and Production]
        rExp[Expense]
        rCust[Customers and Dues]
        rOps[Tables, Waiters, Riders, Printers]
        rRep[Reports]
        rH --- rDash
        rH --- rCat
        rH --- rSale
        rH --- rQr
        rH --- rPur
        rH --- rProd
        rH --- rExp
        rH --- rCust
        rH --- rOps
        rH --- rRep
        rCat --- rSale
        rQr --- rSale
        rSale --- rCust
        rSale --- rOps
        rPur --- rProd
        rProd --- rCat
        rDash --- rRep
    end

    subgraph ERP["3. ERP"]
        eH{{ERP}}
        eCat[Product Catalog]
        eCust[Customers and Vendors]
        eSale[Sale Orders, Sales, DC]
        ePur[Purchases]
        eProd[Production and Forecasting]
        eExp[Expense]
        eFin[Finances and Vouchers]
        eCrm[CRM]
        eRep[Reports]
        eH --- eCat
        eH --- eCust
        eH --- eSale
        eH --- ePur
        eH --- eProd
        eH --- eExp
        eH --- eFin
        eH --- eCrm
        eH --- eRep
        eCat --- eSale
        eCat --- ePur
        eCust --- eSale
        eSale --- eFin
        ePur --- eFin
        eProd --- eCat
        eCrm --- eCust
        eExp --- eFin
    end

    subgraph INS["4. Installment Software"]
        iH{{Installment}}
        iCat[Product Catalog]
        iCust[Customers and Vendors]
        iSale[Sales and Quick Plans]
        iRcv[Receive Installments]
        iPur[Purchases]
        iExp[Expense]
        iHrm[HRM and Payroll]
        iRep[Reports]
        iH --- iCat
        iH --- iCust
        iH --- iSale
        iH --- iRcv
        iH --- iPur
        iH --- iExp
        iH --- iHrm
        iH --- iRep
        iCat --- iSale
        iCust --- iSale
        iSale --- iRcv
        iRcv --- iRep
        iPur --- iCat
        iHrm --- iExp
    end

    subgraph POS["5. POS System"]
        pH{{POS}}
        pCat[Product Catalog]
        pCust[Customers and Vendors]
        pSale[Sales and Returns]
        pPur[Purchases]
        pExp[Expense]
        pRep[Reports]
        pH --- pCat
        pH --- pCust
        pH --- pSale
        pH --- pPur
        pH --- pExp
        pH --- pRep
        pCat --- pSale
        pCust --- pSale
        pPur --- pCat
        pSale --- pRep
    end

    subgraph HMS["6. Hospital Management"]
        hH{{HMS}}
        hOpd[OPD]
        hIpd[IPD]
        hSpec[Dentistry, Eye, Dermatology]
        hOt[Operation Theatre]
        hIcu[ICU]
        hAmb[Ambulance]
        hLab[Laboratory]
        hRad[Radiology]
        hPhm[Pharmacy]
        hBlood[Blood Bank]
        hCssd[CSSD]
        hAcc[Accounts and Assets]
        hCctv[CCTV]
        hRep[Reports]
        hH --- hOpd
        hH --- hIpd
        hH --- hSpec
        hH --- hOt
        hH --- hIcu
        hH --- hAmb
        hH --- hLab
        hH --- hRad
        hH --- hPhm
        hH --- hBlood
        hH --- hCssd
        hH --- hAcc
        hH --- hCctv
        hH --- hRep
        hOpd --- hLab
        hOpd --- hRad
        hOpd --- hPhm
        hOpd --- hIpd
        hIpd --- hOt
        hIpd --- hIcu
        hOt --- hCssd
        hOt --- hBlood
        hAmb --- hIpd
        hPhm --- hAcc
        hLab --- hAcc
    end

    subgraph LAB["7. Lab Management"]
        lH{{Lab}}
        lPat[Patients]
        lTest[Tests and Samples]
        lReag[Reagents]
        lInv[Invoices and Sales]
        lMed[Medical Reports]
        lCon[Contracts and Site Managers]
        lPur[Purchases and Expense]
        lHrm[HRM and Payroll]
        lRep[Reports]
        lH --- lPat
        lH --- lTest
        lH --- lReag
        lH --- lInv
        lH --- lMed
        lH --- lCon
        lH --- lPur
        lH --- lHrm
        lH --- lRep
        lPat --- lTest
        lPat --- lInv
        lTest --- lReag
        lTest --- lMed
        lCon --- lInv
        lPur --- lReag
        lHrm --- lPur
    end

    ROOT ==> cH
    ROOT ==> rH
    ROOT ==> eH
    ROOT ==> iH
    ROOT ==> pH
    ROOT ==> hH
    ROOT ==> lH

    ENG[["Report Engine<br/>2000+ reports per module"]]
    cRep --> ENG
    rRep --> ENG
    eRep --> ENG
    iRep --> ENG
    pRep --> ENG
    hRep --> ENG
    lRep --> ENG
    ENG --> XLS[Excel]
    ENG --> PDF[PDF]
    ENG --> PRT[Print]

    classDef root fill:#2BC997,stroke:#ffffff,color:#0b1220,stroke-width:3px
    classDef hub fill:#0f766e,stroke:#2BC997,color:#ffffff,stroke-width:2px
    classDef mod fill:#0f3d3a,stroke:#2BC997,color:#ffffff
    classDef rep fill:#0b1220,stroke:#2BC997,color:#2BC997,stroke-width:2px
    classDef out fill:#2BC997,stroke:#0b1220,color:#0b1220
    class ROOT root
    class cH,rH,eH,iH,pH,hH,lH hub
    class cPkg,cDlr,cRec,cBill,cMsg,cCmp,cExp,cHrm,rDash,rCat,rSale,rQr,rPur,rProd,rExp,rCust,rOps,eCat,eCust,eSale,ePur,eProd,eExp,eFin,eCrm,iCat,iCust,iSale,iRcv,iPur,iExp,iHrm,pCat,pCust,pSale,pPur,pExp,hOpd,hIpd,hSpec,hOt,hIcu,hAmb,hLab,hRad,hPhm,hBlood,hCssd,hAcc,hCctv,lPat,lTest,lReag,lInv,lMed,lCon,lPur,lHrm mod
    class cRep,rRep,eRep,iRep,pRep,hRep,lRep,ENG rep
    class XLS,PDF,PRT out
```

| # | Product | Built for | Core modules |
|:-:|---|---|---|
| 1 | **Cable Management** | Cable and internet operators | Packages, dealers, recovery officers, bills, collections, SMS, complaints |
| 2 | **Restaurant Management (RMS)** | Restaurants and cafes | POS, QR self order, recipes, tables, waiters, riders, printers |
| 3 | **ERP** | Trading and manufacturing | Sales orders, purchases, production, finances, vouchers, CRM |
| 4 | **Installment Software** | Installment and credit sellers | Quick plans, installment receiving, customer dues |
| 5 | **POS System** | Retail shops | Fast billing, returns, stock, purchases, expenses |
| 6 | **Hospital Management (HMS)** | Hospitals and clinics | OPD, IPD, OT, ICU, pharmacy, lab, radiology, blood bank, accounts |
| 7 | **Lab Management** | Diagnostic labs | Patients, tests, samples, reagents, medical reports, contracts |

Every product also includes HRM, payroll, expenses, roles and permissions where the business needs them.

---

## What I Deliver

<table>
<tr>
<td width="33%" valign="top">

### Point of Sale
Retail, restaurant and salon POS with shifts, counters, branches, taxes, discounts, thermal receipts and offline mode.

</td>
<td width="33%" valign="top">

### ERP
Sales, purchase, inventory, accounts, HRM, payroll, duty rosters and leave workflows in one connected system.

</td>
<td width="33%" valign="top">

### Healthcare
Hospital management with patient registration, OPD and emergency visits, tokens, lab ordering, billing and pharmacy slips.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### Reports
Clean reports with filters, PDF, Excel and print in one click. Custom PDF headers and footers for every client brand.

</td>
<td width="33%" valign="top">

### Dashboards
Live sales, customers, operations and marketing numbers, so owners see how the business is doing at a glance.

</td>
<td width="33%" valign="top">

### Automation
Biometric attendance sync, web scraping, print servers and desktop tools that remove repetitive manual work.

</td>
</tr>
</table>

---

## Featured Systems

| System | Impact for the client |
|---|---|
| **Cable Management** | Packages, dealers and recovery officers in one place, bills created and collections tracked without paper registers |
| **Restaurant Management** | Faster billing, QR self ordering, recipe-based costing, kitchen and counter control |
| **ERP** | Sales, purchase, production and accounts connected, so owners see real profit not guesses |
| **Installment Software** | Quick plans and installment receiving, so due dates and recoveries are never missed |
| **POS System** | Fast, clean billing for shops, with stock and returns always correct |
| **Hospital Management** | OPD to IPD, lab, radiology, pharmacy, blood bank and accounts in one hospital system |
| **Lab Management** | Patient, sample and report flow for diagnostic labs, with contracts and invoicing |

---

## Skills

<div align="center">

![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=2BC997)
![PHP](https://img.shields.io/badge/PHP-0d1117?style=for-the-badge&logo=php&logoColor=2BC997)
![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=for-the-badge&logo=javascript&logoColor=2BC997)
![SQL](https://img.shields.io/badge/SQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=2BC997)
![Django](https://img.shields.io/badge/Django-0d1117?style=for-the-badge&logo=django&logoColor=2BC997)
![Laravel](https://img.shields.io/badge/Laravel-0d1117?style=for-the-badge&logo=laravel&logoColor=2BC997)
![MySQL](https://img.shields.io/badge/MySQL-0d1117?style=for-the-badge&logo=mysql&logoColor=2BC997)
![Pandas](https://img.shields.io/badge/Pandas-0d1117?style=for-the-badge&logo=pandas&logoColor=2BC997)
![Power BI](https://img.shields.io/badge/Power%20BI-0d1117?style=for-the-badge&logo=power-bi&logoColor=2BC997)
![Selenium](https://img.shields.io/badge/Selenium-0d1117?style=for-the-badge&logo=selenium&logoColor=2BC997)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=2BC997)
![Git](https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=2BC997)

</div>

---

## GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=aftabhussainshar&show_icons=true&hide_border=true&bg_color=0d1117&title_color=2BC997&icon_color=2BC997&text_color=c9d1d9&ring_color=2BC997" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aftabhussainshar&layout=compact&hide_border=true&bg_color=0d1117&title_color=2BC997&text_color=c9d1d9" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=aftabhussainshar&hide_border=true&background=0d1117&stroke=2BC997&ring=2BC997&fire=2BC997&currStreakLabel=2BC997&sideLabels=8b949e&dates=8b949e&currStreakNum=ffffff&sideNums=ffffff" />

</div>

---

## Experience

| Role | Company | Period |
|---|---|---|
| PHP Developer | Mastero Technology, Karachi | Jan 2023 - Present |
| Web Scraping and Automation Specialist | AESTECH, Karachi | Jun 2023 - Present |
| Web Developer | ICREATIVEZ Technologies, Karachi | Jun 2022 - Dec 2023 |
| Python Freelancer | Fiverr and Upwork | Jan 2021 - Present |
| Database Administrator | Shah Abdul Latif University | Jun 2019 - Nov 2019 |

<details>
<summary><b>Education and Certifications</b></summary>
<br/>

| Credential | Institution | Year |
|---|---|---|
| B.Sc. Computer Science | Shah Abdul Latif University Khairpur | 2018 - 2022 |
| Google Data Analytics Certificate | Google and Coursera | 2022 - 2023 |
| WordPress Development Course | IBA Sukkur | 2022 |
| Certificate in Information Technology | Technocrat, Khairpur | 2019 |

</details>

---

## Work With Me

<div align="center">

**Need a POS, ERP, HIMS, CRM or a custom business system? Let's build it.**

<a href="mailto:a03003132335@gmail.com"><img src="https://img.shields.io/badge/Email-2BC997?style=for-the-badge&logo=gmail&logoColor=0d1117" /></a>
<a href="https://linkedin.com/in/aftab-hussain-912853245"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=2BC997" /></a>
<a href="https://twitter.com/aftab_hussains"><img src="https://img.shields.io/badge/Twitter-0d1117?style=for-the-badge&logo=twitter&logoColor=2BC997" /></a>
<a href="https://fb.com/zobairali.pathan"><img src="https://img.shields.io/badge/Facebook-0d1117?style=for-the-badge&logo=facebook&logoColor=2BC997" /></a>
<a href="https://github.com/aftabhussainshar"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=2BC997" /></a>

</div>
