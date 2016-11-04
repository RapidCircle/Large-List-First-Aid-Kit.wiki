Let’s work through an example of a Document Library called “Project Documents” that
* Contains 18,000 documents, spread equally across the root folder and 3 customer subfolders
* The documents are owned by 6 people, including yourself.
* There is a priority field (1-10), Classification (3), Language (7) and Business (5)

Described here are views on the library, and how they are impacted by the LVT **(before optimization)**

* View 1: Sort by Modified Date, descending, item limit restricted to 100. 
 * Subject to LVT: All items have to be evaluated to determine the order they should be shown. 
* View 2: View documents for a specific customer, grouped by Priority.
 * May be Subject to LVT: Where a folder contains < 5,000 items, you will not hit a LVT, and be able to group by Priority. Where a folder has >5,000 you will be subject to the LVT.
* View 3: Show only documents where I’m an Author or Editor. 
 * Subject to LVT: All items have to be evaluated to check Author or Editor, more than 5,000 in result set. 
* Advanced View 4: Where Language is Dutch, and Classification is Most Confidential. 
 * Subject to LVT: All items have to be evaluated to check author, more than 5,000 in result set. 
