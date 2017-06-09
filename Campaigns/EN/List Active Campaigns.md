# About
* Lists active campaigns

# Parameters
* start = pozitia de pornire a listei de campanii returnate
* limit = numarul maxim de campanii returnate
* date_from = data de inceput
* date_to = data de sfarsit
* search = cautare in functie de numele campaniei

# Response
An object with the following attributes
* limit = maximum number of returned campaigns
* start = start position
* moreavailable = 1 -> there are more campaigns that haven't been returned, 0 -> there are no more campaigns to be returned
* data = campaign's data -> array
  * nume_campanie = campaign's name
  * discount = discount value percent
  * data_creare = campaign's creation date
  * data_start = campaign's starting date
  * data_end = campaign's end date
* count = the total number of campaigns that correspond to the filter rules

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php)