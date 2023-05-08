Welcome to the ISO6391 wiki!

const LANG is a array of language arrays. Structure is: 
```
cont LANG = [
   [ language_code, locale_code, language_name, BOOL ]
];
```

| name | description | 
| -------- | -------- | 
| language_code | The 2-letter locale code is called a "language code" or "language tag." These codes are used to identify languages and are defined by the International Organization for Standardization (ISO) in the ISO 639-1 standard. The codes consist of two lowercase letters and are used to indicate the language of a document, website, or other text-based content. | 
| locale_code | The construct "de_DE" or "de-DE" is called a "locale identifier," "locale code," or "language tag." Both "de_DE" and "de-DE" are commonly used to represent the German language as it is spoken in Germany. In general, the format "language_REGION" (e.g., "de_DE" or "en_US") is used to represent a specific variant of a language that is spoken in a particular region or country. The first part of the code, before the underscore or hyphen, represents the language itself (in this case, "de" for German), while the second part represents the region or country where the language is spoken (in this case, "DE" for Germany). Both the underscore and hyphen are acceptable as a separator in locale codes, but the hyphen is the preferred separator according to the IETF BCP 47 standard, which is widely used in the tech industry. So, if you're unsure which one to use, it's best to go with the hyphenated version (e.g., "de-DE"). |
| language_name |  |
| BOOL | TRUE = the language has living speakers FALSE - extincted |












Sources:   
https://iso639-3.sil.org/about/relationships  
https://w3c.github.io/ltli  