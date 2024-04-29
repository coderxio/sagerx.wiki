# FDA NDC Directory

Short Description: Product listing data submitted for all finished drugs including prescription and over-the-counter drugs, approved and unapproved drugs and repackaged and relabeled drugs.
Status: Done
Data Source: FDA (https://www.notion.so/FDA-fa827c77f14f477f9cdb1669cf487614?pvs=21)
Update Frequency: Daily
Staging Data: FDA NDC Class (https://www.notion.so/FDA-NDC-Class-4c44282f717740938d5f906e3c05d1ea?pvs=21), Orange Book NDC (https://www.notion.so/Orange-Book-NDC-7b36ac1da58045f9adf5ab647e60ec03?pvs=21), FDA NDC (https://www.notion.so/FDA-NDC-546592ca66a34fa9af69aee0178a1040?pvs=21), FDA NDC Substance (https://www.notion.so/FDA-NDC-Substance-0ab6de66c0fe4bd987b46ebcb34d6208?pvs=21)

# FDA NDC Directory

## Description

Drug establishments are required to provide FDA with a current list of all drugs manufactured, prepared, propagated, compounded or processed for sale in the U.S. at their facilities. Drugs are identified and reported using a unique, three-segment number called the National Drug Code (NDC) which serves as the FDA’s identifier for drugs. FDA publishes the listed NDC numbers in the [NDC Directory](https://www.accessdata.fda.gov/scripts/cder/ndc/index.cfm) which is updated daily.

The NDC Directory contains information on active and certified finished and unfinished drugs submitted to FDA in structured product labeling (SPL) electronic listing files by labelers. A labeler may be a manufacturer, including a repackager or relabeler, or the entity named on the product label.

The NDC Directory contains product listing data submitted for all finished drugs including prescription and over-the-counter drugs, approved and unapproved drugs and repackaged and relabeled drugs.

The [NDC unfinished drugs database](https://www.accessdata.fda.gov/cder/ndc_unfinished.zip) contains product listing data submitted for all unfinished drugs, including active pharmaceutical ingredients, drugs for further processing and bulk drug substances for compounding.

### **Important considerations about the NDC Directory**

- Inclusion in the NDC Directory does not indicate that FDA has verified the information provided. The content of each NDC Directory entry is the responsibility of the labeler submitting the SPL file.
- Assignment of an NDC number does not in any way denote FDA approval of the product. Any representation that creates an impression of FDA approval because a product has an NDC number is misleading and violates federal law.
- Inclusion in the NDC Directory or assignment of an NDC number does not mean a product is a drug as defined by federal law.
- Inclusion in the NDC Directory does not mean a product is covered or eligible for reimbursement by Medicare, Medicaid or other payers. Assignment of NDC number to non-drug products is prohibited.
- The NDC Directory does not contain all listed drugs. It does not include animal drugs, blood products, drugs manufactured under contract or drugs that are marketed solely as part of a kit or combination product or inner layer of a multi-level packaged product not marketed individually.
- The NDC Directory contains product listing data that have reached the marketing start date and have not reached marketing end date.

### **Adding, correcting or updating the NDC Directory**

Submit a new or updated product listing through SPL to add, correct or update product listing information in the NDC Directory. FDA does not submit or alter registration or listing data. Accuracy of the listing data is the responsibility of the company submitting the information to FDA. The agency monitors data accuracy and integrity through its [compliance program](https://www.fda.gov/Drugs/GuidanceComplianceRegulatoryInformation/DrugRegistrationandListing/ucm531142.htm). See the [DRLS instructions](https://www.fda.gov/drugs/drug-registration-and-listing-system-drls-and-edrls/electronic-drug-registration-and-listing-instructions) for more information.

## Airflow DAG

[fda_ndc](https://github.com/coderxio/sagerx/tree/main/airflow/dags/fda_ndc)

## Table info

[fda_ndc_product](https://dbt.sagerx.io/#!/source/source.sagerx.fda_ndc.fda_ndc_product)

[fda_ndc_package](https://dbt.sagerx.io/#!/source/source.sagerx.fda_ndc.fda_ndc_package)

- Old table info
    
    ### FDA product
    
    [NDC Product File Definitions](https://www.fda.gov/drugs/drug-approvals-and-databases/ndc-product-file-definitions)
    
    Package data can be found in the Packages file, linked by the ProductID field.
    
    Reference code names (translations) are included instead of the codes themselves.
    
    Fields that have multiple values are identified with an “MV” after their name. Values are concatenated together by a semi-colon “;”.
    
    If the term NULL appears after an element name, it means there may be records where no value is provided.
    
    | Column Name | Column Description | Details |
    | --- | --- | --- |
    | index |  |  |
    | productid | ProductID is a concatenation of the NDCproduct code and SPL documentID. It is included to help prevent duplicate rows from appearing when joining the product and package files together. It has no regulatory value or significance. | text/string |
    | productndc | The labeler code and product code segments of the National Drug Code number, separated by a hyphen. Asterisks are no longer used or included within the product code segment to indicate certain configurations of the NDC.  http://www.fda.gov/edrls under Structured Product Labeling Resources. | text/string |
    | producttypename | Indicates the type of product, such as Human Prescription Drug or Human OTC Drug. This data element corresponds to the “Document Type” of the SPL submission for the listing. The complete list of codes and translations can be found at | text/string |
    | proprietaryname* | Also known as the trade name. It is the name of the product chosen by the labeler. | text/string |
    | proprietarynamesuffix* | A suffix to the proprietary name, a value here should be appended to the ProprietaryName field to obtain the complete name of the product. This suffix is often used to distinguish characteristics of a product such as extended release (“XR”) or sleep aid (“PM”). Although many companies follow certain naming conventions for suffices, there is no recognized standard. | NULL,text/string |
    | nonproprietaryname | Sometimes called the generic name, this is usually the active ingredient(s) of the product. | text/string,MV |
    | dosageformname | The translation of the DosageForm Code submitted by the firm. The complete list of codes and translations can be found http://www.fda.gov/edrls under Structured Product Labeling Resources. | text/string |
    | routename* | The translation of the Route Code submitted by the firm, indicating route of administration. The complete list of codes and translations can be found at http://www.fda.gov/edrls under Structured Product Labeling Resources. | text/string,MV |
    | startmarketingdate | This is the date that the labeler indicates was the start of its marketing of the drug product. | text/string,include format |
    | endmarketingdate | This is the date the product will no longer be available on the market. If a product is no longer being manufactured, in most cases, the FDA recommends firms use the expiration date of the last lot produced as the EndMarketingDate, to reflect the potential for drug product to remain available after manufacturing has ceased. Products that are the subject of ongoing manufacturing will not ordinarily have any EndMarketingDate. Products with a value in the EndMarketingDate will be removed from the NDC Directory when the EndMarketingDate is reached. | NULL,text/string,include format |
    | marketingcategoryname* | Product types are broken down into several potential Marketing Categories, such as NDA/ANDA/BLA, OTC Monograph, or Unapproved Drug. One and only one Marketing Category may be chosen for a product, not all marketing categories are available to all product types. Currently, only final marketed product categories are included. The complete list of codes and translations can be found at http://www.fda.gov/edrls under Structured Product Labeling Resources. | text/string |
    | applicationnumber* | This corresponds to the NDA, ANDA, or BLA number reported by the labeler for products which have the corresponding Marketing Category designated. If the designated Marketing Category is OTC Monograph Final or OTC Monograph Not Final, then the Application number will be the CFR citation corresponding to the appropriate Monograph (e.g. “part 341”). For unapproved drugs, this field will be null. | NULL,text/string |
    | labelername | Name of Company corresponding to the labeler code segment of the ProductNDC. | text/string |
    | substancename | This is the active ingredient list. Each ingredient name is the preferred term of the UNII code submitted. | text/string,MV |
    | active_numerator_strength | These are the strength values (to be used with units below) of each active ingredient, listed in the same order as the SubstanceName field above. | text/string,MV |
    | active_ingred_unit | These are the units to be used with the strength values above, listed in the same order as the SubstanceName and SubstanceNumber (ActiveNumeratorStrength). | text/string,MV |
    | pharm_classes* | These are the reported pharmacological class categories corresponding to the SubstanceNames listed above. | text/string,MV |
    | deaschedule | This is the assigned DEA Schedule number as reported by the labeler. Values are CI, CII, CIII, CIV, and CV. | text/string |
    | ndc_exclude_flag* | Values = ‘Y’, ‘N’, ‘E’, or ‘I’. This indicates whether the product has been removed/excluded from the NDC Directory for failure to respond to FDA’s requests for correction to deficient or non-compliant submissions (‘Y’), or because the listing certification is expired (‘E’), or because the listing data was inactivated by FDA (‘I’). The PRODUCT.XLS and PRODUCT.TXT files only contain listing records where NDC_EXCLUDE_FLAG=’N’. The PRODUCTS_EXCLUDED.XLS and PRODUCTS_EXCLUDED.TXT file contains all listing records with an NDC_EXCLUDE_FLAG of ‘Y’, ‘E’, and ‘I’. | text/string |
    | listing_record_certified_through | This is the date when the listing record will expire if not updated or certified by the firm. | text/string |
    
    * Not present in fda_unfinished_product
    
    ### FDA package
    
    [NDC Package File Definitions](https://www.fda.gov/drugs/drug-approvals-and-databases/ndc-package-file-definitions)
    
    **Only the OUTERMOST packages and dispensable inner layer packages, reported by firms as part of their product listing submission to the FDA, are included in the NDC Directory.**
    
    This applies to co-packaged products listed as kits and multi-level packaged products.
    
    The inner level of a multi level packaging or components of a kit will be included in the package description of the product to show the relationship between all layers and parts as reported by the listing firm.
    
    If a product contained within a kit is approved/ authorized to be marketed separately, then a separate SPL file must be submitted.
    
    If the inner level of a multi level packaging is a marketable/ dispensable layer, the NDCPackageCode assigned to it should be reported as a separate package code on the same listing SPL.
    
    The relation between different levels of a multi level packaged product or components of a kit is still provided in the package description section. For any additional information, users can go to the FDA Online Label Repository page: [http://labels.fda.gov/](http://labels.fda.gov/)
    
    | Column Name | Column Description | Details |
    | --- | --- | --- |
    | index |  |  |
    | productid | ProductID is a concatenation of the NDCproduct code and SPL documentID. It is included to help prevent duplicate rows from appearing when joining the product and package files together. It has no regulatory value or significance. | text/string |
    | productndc | The labeler code and product code segments of the National Drug Code number, separated by a hyphen. Asterisks are no longer used or included within the product code segment to indicate certain configurations of the NDC. | text/string |
    | ndcpackagecode | The labeler code, product code, and package code segments of the National Drug Code number, separated by hyphens. Asterisks are no longer used or included within the product and package code segments to indicate certain configurations of the NDC. | text/string |
    | packagedescription | A description of the size and type of packaging in sentence form. Multilevel packages will have the descriptions concatenated together. For example: 4 BOTTLES in 1 CARTON/100 TABLETS in 1 BOTTLE. | text/string |
    | startmarketingdate | This is the date that the labeler indicates was the start of its marketing of the drug product. | text/string |
    | endmarketingdate | This is the date the product will no longer be available on the market. If a product is no longer being manufactured, in most cases, the FDA recommends firms use the expiration date of the last lot produced as the EndMarketingDate, to reflect the potential for drug product to remain available after manufacturing has ceased. Products that are the subject of ongoing manufacturing will not ordinarily have any EndMarketingDate. Products with a value in the EndMarketingDate will be removed from the NDC Directory when the EndMarketingDate is reached. | text/string |
    | ndc_exclude_flag* | Values = ‘Y’, ‘N’, ‘E’, or ‘I’. This indicates whether the PACKAGE has been removed/excluded from the NDC Directory for failure to respond to FDA’s requests for correction to deficient or non-compliant submissions (‘Y’), or because the listing certification is expired (‘E’), or because the listing data was inactivated by FDA (‘I’). The PACKAGE.XLS and PACKAGE.TXT files only contain listing records where NDC_EXCLUDE_FLAG=’N’. The PACKAGES_EXCLUDED.XLS and PACKAGES_EXCLUDED.TXT file contains all listing records with an NDC_EXCLUDE_FLAG of ‘Y’, ‘E’, and ‘I’. | text/string |
    | sample_package* | This indicates if the package is to be distributed as a sample package. Values = ‘Y’ or ‘N’ | text/string |
    
    * Not present in fda_unfinished_package
    

## Source links

### Download

[National Drug Code Directory](https://www.fda.gov/drugs/drug-approvals-and-databases/national-drug-code-directory)

- [NDC database file - Text Version (zip format)](https://www.accessdata.fda.gov/cder/ndctext.zip)
- [NDC database file - Excel version (zip format)](https://www.accessdata.fda.gov/cder/ndcxls.zip)
- [NDC unfinished drugs database file (zip format)](https://www.accessdata.fda.gov/cder/ndc_unfinished.zip)
- [NDC database excluded drugs database file (zip format)](https://www.accessdata.fda.gov/cder/ndc_excluded.zip)

Also available as JSON

[](https://open.fda.gov/apis/drug/ndc/download/)

Other downloads

[](https://open.fda.gov/data/downloads/)

### API

[](https://open.fda.gov/apis/drug/ndc/)

On this page