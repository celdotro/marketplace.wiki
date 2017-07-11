# About
* Returns data about import history

# Class
celmarket\Admin\History

# Method
getImportHistory

# Parameters
(fields written in bold characters are mandatory)
* **date_start** = start date
* **date_stop** = end date
* import_type = import type
* page = page number (default 0)

# Response
An object with the following attributes
* (array element) = data about an import
  * data_import = import's date
  * tip_import = import's type
  * fisier = imported file
  * status = import's status
  * rezultate_import = import's results
* total = total number of imports

# Example