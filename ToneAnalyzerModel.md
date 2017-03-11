```php
namespace WatsonSDK\Services;
```

The class of parameters to be sent to ToneAnalyzer service.

> class ToneAnalyzerModel extends ServiceModel

Used to initialize a ToneAnalyzerModel model from the parameters.
>```php
/**
 * Constructor
 */
function __construct($text = '', $tones = NULL, $sentences = NULL, $version = '2016-05-19');
```
| Parameter | Description |
| --------- |-------------|
| text      | Text that contains the content to be analyzed. The Tone Analyzer Service supports up to 128KB of text, or about 1000 sentences. Sentences with less than three words cannot be analyzed. |
| tones     | Filter the results by a specific tone. Valid values for tones are emotion, language, and social.      |
| sentences | Filter your response to remove the sentence level analysis. Valid values for sentences are true and false. This parameter defaults to true when it's not set, which means that a sentence level analysis is automatically provided. Change sentences=false to filter out the sentence level analysis.       |
| version   | The release date of the version of the API to use. Specify the date in “YYYY-MM-DD” format.      |

Tone Analyzer service URL.
>```php
const BASE_URL = 'https://gateway.watsonplatform.net/tone-analyzer/api/v3';
```

Current Tone Analyzer version.
>```php
const VERSION = '2016-05-19';
```

Get `text` that contains the content to be analyzed.
>```php
public function getText();
```

Set `text` to be analyzed.
>```php
public function setText($val);
```

Get `tones` to be filtered.
>```php
public function getTones();
```

Set `tones` to filter the result.
>```php
public function setTones($val);
```

Get `sentences` for filtering sentence level analysis.
>```php
public function getSentences();
```

Set `sentences` for filtering sentence level analysis.
>```php
public function setSentences($val);
```

Get the current `version` used for API call.
>```php
public function getVersion();
```

Set the current `version` used for API call.
>```php
public function setVersion($val);
```
