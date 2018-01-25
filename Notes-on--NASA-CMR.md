  NASA CMR (Core Metadata Repository) is a metadata system that catalogs all data and service metadata records for the EOSDIS system. CMR is the backbone of NASA Earth data search.

  CMR provides RESTful interface for metadata providers. CMR also runs two servers - one for [user acceptance testing (UAT)](https://search.uat.earthdata.nasa.gov/search) and [one for production](https://search.earthdata.nasa.gov). This document explains how to set up account for UAT CMR.  

  It is required to test all metadata with UAT CMR. To supply TerraFusion metadata into CMR, you will need an [UAT account](http://uat.urs.earthdata.nasa.gov/). This account is different from NASA URS account and you need to sign up although you might have NARA URS account already.

  Once you finish signing up for UAT account, you need to contact support@earthdata.ndata.gov with your UAT userid so that NASA CMR team can setup data provider id and associate it with your UAT account. For example, **FUSION** is given to us as data provider id. This id is required when you make [CMR API calls](https://cmr.earthdata.nasa.gov/ingest/site/docs/ingest/api.html). The same id can be linked to many UAT users (e.g., hyoklee and richielo).

  Before you make CMR API calls, it is necessary to generate a new temporary token using your UAT uerid and password. Tokens expire after a certain period. If you don't generate a new token, CMR will return error with invalid token. 

  After ingestion is done, you can search for collection and granule using https://search.uat.earthdata.nasa.gov/search server. Please note that you need to _login first into search server_ to see search result for TerraFusion product because ingested metadata are only visible to account holders. 

 

 