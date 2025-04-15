![](https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/DCEGbrain.png) Image of the "DCEG brain" approached as a cognitive tissue differentially activated (red) by the stimuli of the Biostatistics Branch (each point is a publication annotated to the branch where the work was authored).See also https://epiverse.github.io/pubCloud for live content.

# Files
 All data and code in this [interactive visualization](https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/a83e3a9a9dfe6d897c66762b529245f3/raw/5335e754ed4651c9250fd69d592a9a7aa0d5e8b4/tensorConfig.json) are available in the [public domain with open source](https://github.com/epiverse/pubCloud). This documentation is organized by detailing the generation of each of the **3 key data files** and how they were created: 1) Array of txt; 2) array of tensors created from that text; 3) array of annotations. The SDK was written in JavaScript, packaged as as ES6 modules:

## The SDK
```javascript
pubCloud = await (await import('https://epiverse.github.io/pubCloud/pubCloud.mjs'))
```
## The config file
```javascript
{
  "embeddings": [
    {
      "tensorName": "metaBranch",
      "tensorShape": [
        3075,
        768
      ],
      "tensorPath": "https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/tensorsTitleAbstract20250408.tsv",
      "metadataPath": "https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/metaBranch.tsv"
    }
  ]
}
```
## projecting the config file

[projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/a83e3a9a9dfe6d897c66762b529245f3/raw/5335e754ed4651c9250fd69d592a9a7aa0d5e8b4/tensorConfig.json](https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/a83e3a9a9dfe6d897c66762b529245f3/raw/5335e754ed4651c9250fd69d592a9a7aa0d5e8b4/tensorConfig.json)

## See live tensor and metadata files:

[observablehq.com/@almeidajonas/pubcloud](https://observablehq.com/@almeidajonas/pubcloud)

## [1. List of the PMIDs](https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/5%20years%20data%20publications.tsv)

Click on the link above to get the list of PMIDs of each of the 3,075 research papers parsed unambiguously, all published by researchers at DCEG in the last 5 years.Of the raw grand total of 3438 reports, 3075 were parsed unambiguously. Future wrangling work could increase this number, for example, by relying on [MEDLINE](https://support.edifix.com/support/solutions/articles/1000080355-what-is-medline-format-#:~:text=MEDLINE%20format%20is%20a%20tagged,MEDLINE%20format%20as%20an%20input) as a format.The PMIds of the unambiguously parsed reports can be found at [raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/keyPmids.json](https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/keyPmids.json)

