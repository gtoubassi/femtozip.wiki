# Tutorial

The following walks through generating sample data, building a model, and compressing/decompressing in comparison to gzip.  It is assumed that FemtoZip has been installed and the initial build was done in ~/femtozip (this is do the fzdatagen tool can be run, which is not installed into /usr/local/bin)

### 1. Generate Sample Data

First we use fzdatagen to generate sample data.  fzdatagen generates example json serialized user records, with field values such as first name and last name following a English language character distribution statistics.  First run the tool and make sure it is generating data:

    % ./fzdatagen --num 5
    {"first":"i ftaparrh","last":"hereecseherota","email":"patnsdaatlcih @cktret.com","gender":"m","bday":"1994-6-24"}
    {"first":"lbrdtar","last":"srroaori tsrg","email":"htch lnnh  @gmail.com","gender":"f","bday":"2000-7-19"}
    {"first":"oobn hebigm","last":"teedrcnt","email":"mthaarkduagli@nr r  ebr.edu","gender":"f","bday":"1980-6-21"}
    {"first":"ectlaoorntj","last":"idotnntmo","email":"nre ika@yahoo.com","gender":"m","bday":"1963-5-11"}
    {"first":"siooil","last":"eei erdl","email":"ett mat gee@emmihios rce.edu","gender":"f","bday":"1976-8-9"}

