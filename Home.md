# Welcome to the storm-crawler wiki!

## Getting Started
* [Introduction](Start/Introduction)
* [Configuration](Start/Confiuration): how to configure the storm-crawler
* [Registering Metadata for Serialization](Start/Registering-Metadata-for-Serialization): If your topology doesn't extend `ConfigurableTopology`, you will need to manually register storm-crawler's `Metadata` class for serialization in Storm.
* [Status Streams](Start/statusStream.md): Understanding how streams are used in Storm Crawler
* [Debug with Eclipse](Start/Debug-with-Eclipse)

## Components
* Bolts
  * [FetcherBolt(s)](Components/Bolts/FetcherBolt(s))
  * [IndexingBolts](Components/Bolts/IndexingBolts)
  * [JSoupParserBolt](Components/Bolts/JSoupParserBolt): parse HTML documents
  * [SiteMapParserBolt](Components/Bolts/SiteMapParserBolt): how to handle sitemaps
* Filters
  * [ParseFilters](Components/Filters/ParseFilters): extract metadata from documents
  * [URLFilters](Components/Filters/URLFilters): how to filter or normalise outlinks
* Protocol
  * [Protocols](Components/Protocol/Protocols): Network protocols that are usable in storm-crawler

## Resources
* [Presentations](Resources/Presentations)
* [Powered By](Resources/Powered-By)

## Sponsors
* [[Sponsors]]
