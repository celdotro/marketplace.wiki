# CEL.ro: Marketplace
[![Latest Stable Version](https://poser.pugx.org/celdotro/marketplace/v/stable?format=flat-square)](https://packagist.org/packages/celdotro/marketplace)
[![Total Downloads](https://poser.pugx.org/celdotro/marketplace/downloads?format=flat-square)](https://packagist.org/packages/celdotro/marketplace)
[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://raw.githubusercontent.com/celdotro/marketplace/master/LICENSE)
[![Latest Unstable Version](https://poser.pugx.org/celdotro/marketplace/v/unstable?format=flat-square)](https://packagist.org/packages/celdotro/marketplace#dev-master)

[![GitHub issues](https://img.shields.io/github/issues/celdotro/marketplace.svg?style=flat-square)](https://github.com/celdotro/marketplace/issues)
[![GitHub stars](https://img.shields.io/github/stars/celdotro/marketplace.svg?style=flat-square)](https://github.com/celdotro/marketplace/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/celdotro/marketplace.svg?style=flat-square)](https://github.com/celdotro/marketplace/network)

# About
This WIKI provides clarifications for programmers that wish to implement CEL.ro's API Wrapper in order to connect their own applications to CEL Marketplace.  
This WIKI contains general instructions about the wrapper's usage. In order to see examples implemented in PHP, please visit: [https://github.com/celdotro/marketplace_examples](https://github.com/celdotro/marketplace_examples)

# Structure
The WIKI has a 2 level structure:
1. This level usually contains general information about a specific capability and a list of methods implemented by the API. By exception, installation instructions and general information also belong to this level.
2. This level is made up of 4 parts:  
   1. About = general information about the method  
   2. Class = used class (with namespace)
   3. Method = method's name
   4. Parameters = details about the method's parameters  
   5. Response = the response returned by the API's method  
   6. Example = link to the example from [marketplace_examples](https://github.com/celdotro/marketplace_examples)  

# Contents
* [Install](https://github.com/celdotro/marketplace/wiki/Install)
* [General information](https://github.com/celdotro/marketplace/wiki/General-Information)
* [AWB](https://github.com/celdotro/marketplace/wiki/AWB-(en))
  * [Import](https://github.com/celdotro/marketplace/wiki/AWB-Import)
  * [Delete](https://github.com/celdotro/marketplace/wiki/AWB-Delete)
  * [Print](https://github.com/celdotro/marketplace/wiki/AWB-Print)
* [Campaigns](https://github.com/celdotro/marketplace/wiki/Campaigns-(en))
  * [Add campaign](https://github.com/celdotro/marketplace/wiki/Add-Campaign)
  * [Save campaign](https://github.com/celdotro/marketplace/wiki/Save-Campaign)
  * [Read campaign](https://github.com/celdotro/marketplace/wiki/Read-Campaign)
  * [Add product to campaign](https://github.com/celdotro/marketplace/wiki/Add-Product-to-Campaign)
  * [Save product in campaign](https://github.com/celdotro/marketplace/wiki/Save-Product-in-Campaign)
  * [Remove product from campaign](https://github.com/celdotro/marketplace/wiki/Remove-Product-from-Campaign)
  * [List active campaigns](https://github.com/celdotro/marketplace/wiki/List-Active-Campaigns)
* [Invoices](https://github.com/celdotro/marketplace/wiki/Invoices-(en))
  * [Generate invoice](https://github.com/celdotro/marketplace/wiki/Generate-invoice)
  * [Print invoice](https://github.com/celdotro/marketplace/wiki/Print-Invoice)
  * [Remove invoice](https://github.com/celdotro/marketplace/wiki/Remove-Invoice)
* [Orders](https://github.com/celdotro/marketplace/wiki/Orders)
  * [List](https://github.com/celdotro/marketplace/wiki/List-orders)
  * [Update](https://github.com/celdotro/marketplace/wiki/Update-orders)
  * [Order's data](https://github.com/celdotro/marketplace/wiki/Order-data)
  * [Cancel](https://github.com/celdotro/marketplace/wiki/Cancel-Order)
  * [Summary](https://github.com/celdotro/marketplace/wiki/Orders-summary)
  * [Set AWB data](https://github.com/celdotro/marketplace/wiki/Set-AWB-Info)
  * [Add products to order](https://github.com/celdotro/marketplace/wiki/Add-products-to-order)
  * [Remove product model from order](https://github.com/celdotro/marketplace/wiki/Remove-product-model-from-order)
  * [Confirm order](https://github.com/celdotro/marketplace/wiki/Confirm-order)
  * [List cancelling statuses](https://github.com/celdotro/marketplace/wiki/List-order-cancelling-statuses)
* [Pages](https://github.com/celdotro/marketplace/wiki/Pages-(en))
  * [List](https://github.com/celdotro/marketplace/wiki/List-pages)
  * [Save](https://github.com/celdotro/marketplace/wiki/Save-pages)
  * [Remove](https://github.com/celdotro/marketplace/wiki/Remove-page)
* [Products](https://github.com/celdotro/marketplace/wiki/Products-(en))
  * [List categories](https://github.com/celdotro/marketplace/wiki/List-categories)
  * [List products](https://github.com/celdotro/marketplace/wiki/List-products)
  * [Import products](https://github.com/celdotro/marketplace/wiki/Import-products)
  * [Add bonus](https://github.com/celdotro/marketplace/wiki/Add-bonus)
  * [Get bonus](https://github.com/celdotro/marketplace/wiki/List-bonus)
  * [Delete bonus](https://github.com/celdotro/marketplace/wiki/Delete-bonus)
  * [Update data](https://github.com/celdotro/marketplace/wiki/Update-product-data)
  * [List characteristics of a category](https://github.com/celdotro/marketplace/wiki/List-characteristics-of-a-category)
  * [Add new values to a characteristic](https://github.com/celdotro/marketplace/wiki/Add-new-values-to-a-characteristic)
  * [List filters](https://github.com/celdotro/marketplace/wiki/List-filters)
  * [List mandatory characteristics of a category](https://github.com/celdotro/marketplace/wiki/List-mandatory-charactersitics-for-a-category)
* [Email](https://github.com/celdotro/marketplace/wiki/Email-(EN))
  * [Predefined email list for orders](https://github.com/celdotro/marketplace/wiki/Predefined-email-list-for-orders)
  * [Get client emails for an order](https://github.com/celdotro/marketplace/wiki/Get-client-emails-for-an-order)
  * [Send predefined order email](https://github.com/celdotro/marketplace/wiki/Send-predefined-order-email)
  * [Send custom order email](https://github.com/celdotro/marketplace/wiki/Send-custom-order-email)
* [Administrative information](https://github.com/celdotro/marketplace/wiki/Administrative-information)
  * [Invoices payment data](https://github.com/celdotro/marketplace/wiki/Invoices-payment-data)
  * [Detailed payments for an invoice](https://github.com/celdotro/marketplace/wiki/Detailed-payment-data-for-an-invoice)
  * [Import history](https://github.com/celdotro/marketplace/wiki/Import-history)
  * [Add address](https://github.com/celdotro/marketplace/wiki/Add-address)
  * [Edit address](https://github.com/celdotro/marketplace/wiki/Edit-address)
  * [List addresses](https://github.com/celdotro/marketplace/wiki/List-addresses)
  * [Delete address](https://github.com/celdotro/marketplace/wiki/Delete-address)