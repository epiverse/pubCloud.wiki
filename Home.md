![](https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/DCEGbrain.png) Image of the "DCEG brain" having part of its cognitive tissue differentially activation (red) by the stimuli of Biostatistics and Bioinformatics ...

# Files
 All data and code in this [interactive visualization](https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/12bb71db008958531bb3786b825f84a2/raw/59c4aea161a02dd34e938d14a22d20bf4bbea098/tensorsTitleAbstract20250408_config.json) are available in the [public domain with open source](https://github.com/epiverse/pubCloud). This documentation is organized by detailing the generation of each of the 3 key datafiles and how they were created. The SDK was written in JavaScript, packaged as as ES6 modules:

```javascript
pubCloud = await (await import('https://epiverse.github.io/pubCloud/pubCloud.mjs'))
```

## [1. List of the PMIDs](https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/5%20years%20data%20publications.tsv) 

List of the PMIDs of each of the 3,075 research papers considered, all published by researchers at DCEG in the last 5 years.