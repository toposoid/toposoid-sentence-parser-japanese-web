# toposoid-sentence-parser-japanese-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This Microservice analyzes the predicate argument structure of Japanese sentences and outputs the result in JSON.

[![Unit Test And Build Image Action](https://github.com/toposoid/toposoid-sentence-parser-web/actions/workflows/action.yml/badge.svg)](https://github.com/toposoid/toposoid-sentence-parser-web/actions/workflows/action.yml)


## Requirements
* Docker version  29.4.x, or later
* docker compose version 5.1.x

### Memory requirements For Standalone
* Required: at least 4GB of RAM
* Required: at least 17GB of HDD(Docker Image Size)

## Setup For Standalone
```bssh
docker compose up -d
```
The first startup takes a long time until docker pull finishes.


echo 

## Usage
- Execute the following on the Docker host.
```bash
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-sentence-parser-japanese-web/ {print $1}') bash -c "cd /app/toposoid-sentence-parser-japanese-web && ./get_test_token.sh") | curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$(printf '%s' "$TOKEN" | tr -d '\r\n')'"}' -d '{
  "premise": [],
  "claim": [
    {
      "propositionId": "612bf3d6-bdb5-47b9-a3a6-185015c8c414",
      "sentenceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170",
      "knowledge": {
        "sentence": "案ずるより産むが易し。",
        "lang": "ja_JP",
        "extentInfoJson": "{}",
        "isNegativeSentence": false,
        "knowledgeForImages": [],
        "knowledgeForTables": [],
        "knowledgeForDocument": {
          "id": "",
          "filename": "",
          "url": "",
          "titleOfTopPage": ""
        },
        "documentPageReference": {
          "pageNo": -1,
          "references": [],
          "tableOfContents": [],
          "headlines": []
        }
      }
    }
  ],
  "actionModeType": 0
}' http://localhost:9001/analyze
```
Currently, isNegativeSentence is always set to false when registering data.

### Output
```json
{
  "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "4a2994a1-ec7a-438b-a290-0cfb563a5170-2": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "易し。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "やさし。",
            "normalizedNameYomi": "やさしい",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "易しい",
            "currentId": 2,
            "morphemes": [
              "形容詞,*,イ形容詞イ段,文語基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "612bf3d6-bdb5-47b9-a3a6-185015c8c414",
          "nodeId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-2",
          "sentenceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170"
        },
        "4a2994a1-ec7a-438b-a290-0cfb563a5170-1": {
          "localContext": {
            "domains": {
              "産む": "家庭・暮らし"
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "産むが",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "うむが",
            "normalizedNameYomi": "うむ",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "産む",
            "currentId": 1,
            "morphemes": [
              "動詞,*,子音動詞マ行,基本形",
              "助詞,接続助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "連用"
          },
          "propositionId": "612bf3d6-bdb5-47b9-a3a6-185015c8c414",
          "nodeId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-1",
          "sentenceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170"
        },
        "4a2994a1-ec7a-438b-a290-0cfb563a5170-0": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "案ずるより",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "あんずるより",
            "normalizedNameYomi": "あんずる",
            "parentId": 1,
            "isDenialWord": false,
            "normalizedName": "案ずる",
            "currentId": 0,
            "morphemes": [
              "動詞,*,ザ変動詞,基本形",
              "助詞,接続助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "連用"
          },
          "propositionId": "612bf3d6-bdb5-47b9-a3a6-185015c8c414",
          "nodeId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-0",
          "sentenceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-2",
          "sourceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-1",
          "logicType": "-",
          "caseStr": "連用"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-1",
          "sourceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170-0",
          "logicType": "-",
          "caseStr": "連用"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "612bf3d6-bdb5-47b9-a3a6-185015c8c414",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "4a2994a1-ec7a-438b-a290-0cfb563a5170",
        "sentenceId": "4a2994a1-ec7a-438b-a290-0cfb563a5170",
        "sentence": "案ずるより産むが易し。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": [],
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 0,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}
```


# Note
* This microservice uses 9001 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.
* The meaning of premise is a premise as a proposition, and it corresponds to A of A → B in a logical formula. Therefore, it is set when there is a condition for the claim. Unless there are special conditions, it is not necessary to set the premise.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.


## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
