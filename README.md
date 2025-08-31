{
  "nodes": [
    {
      "parameters": {},
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        -800,
        32
      ],
      "id": "eb17e2dd-b42d-4a7a-b200-0b57dbb67ebd",
      "name": "When clicking ‘Execute workflow’"
    },
    {
      "parameters": {
        "url": "https://newsapi.org/v2/everything?q=teknoloji&language=tr&sortBy=popularity&pageSize=1&apiKey=fbfce9b0f1bb4d6a855a6dc675381b27",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "X-Api-Key",
              "value": "fbfce9b0f1bb4d6a855a6dc675381b27"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        -592,
        32
      ],
      "id": "cee5a4ac-f9a7-450a-8b6b-e6db8a220bdb",
      "name": "HTTP Request"
    },
    {
      "parameters": {
        "jsCode": "// Code Node'a gelen tüm input item'larını döngüye alıyoruz.\n// HTTP Request'ten genellikle tek bir haber item'ı geleceği için bu döngü bir kez çalışır.\nconst outputItems = []; // Çıktı olarak döndüreceğimiz öğeleri tutacak bir dizi oluşturuyoruz\n\nfor (const item of $input.all()) {\n  let imageUrl = ''; // Başlangıçta imageUrl'i boş bir string olarak tanımlıyoruz\n\n  // HTTP Request çıktısındaki 'articles' dizisine erişiyoruz.\n  const articles = item.json.articles;\n\n  // 'articles' dizisi varsa ve boş değilse, ilk makaleyi hedefliyoruz.\n  if (articles && articles.length > 0) {\n    const firstArticle = articles[0];\n\n    // İlk makaleden başlık, açıklama ve URL'i alıyoruz.\n    const title = firstArticle.title || ''; // Başlık yoksa boş string\n    const description = firstArticle.description || ''; // Açıklama yoksa boş string\n    const url = firstArticle.url || ''; // URL yoksa boş string\n\n    // 'urlToImage' alanından görsel URL'ini alıyoruz.\n    if (firstArticle.urlToImage) {\n      imageUrl = firstArticle.urlToImage;\n    }\n\n    // 'content' alanını alıyoruz ve başındaki HTML etiketlerini temizliyoruz (örn: 'p>')\n    let content = firstArticle.content || '';\n    if (content.startsWith('p&gt;')) {\n      content = content.substring(4).trim(); // 'p&gt;' kısmını ve boşlukları kaldır\n    }\n    // Eğer sonunda '[+XXX chars]' varsa bunu da kaldırabiliriz.\n    const charsMatch = content.match(/\\[\\+\\d+ chars\\]$/);\n    if (charsMatch) {\n      content = content.substring(0, charsMatch.index).trim();\n    }\n\n\n    // Mevcut input item'ının JSON verisine yeni alanları ekliyoruz.\n    // Bu, orijinal veriyi korurken yeni bilgiyi eklemenin modern n8n yoludur.\n    const newItemJson = {\n      ...item.json, // Orijinal JSON verilerini kopyala\n      title: title, // Düzeltilmiş başlık\n      description: description, // Düzeltilmiş kısa açıklama\n      url: url, // Haber URL'i\n      content: content, // Temizlenmiş uzun açıklama\n      imageUrl: imageUrl // Görsel URL'i\n    };\n\n    // İşlenmiş öğeyi çıktı dizisine ekle\n    outputItems.push({ json: newItemJson });\n  } else {\n    // Eğer hiç makale bulunamazsa boş bir öğe döndürebiliriz\n    outputItems.push({ json: {} });\n  }\n}\n\n// Tüm işlenmiş öğeleri döndür.\nreturn outputItems;"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        -384,
        32
      ],
      "id": "2f3a82ab-f078-49bd-b170-b6cdf9319f28",
      "name": "Code"
    },
    {
      "parameters": {
        "url": "={{ $json.articles[0].urlToImage }}",
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        96,
        -160
      ],
      "id": "3619a125-5cdb-49f0-b5be-4799c68e5157",
      "name": "HTTP Request1"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "add77912-d673-4d57-9f87-d79f735ada4c",
              "name": "baslik",
              "value": "={{ $json.articles[0].title }}",
              "type": "string"
            },
            {
              "id": "28183995-8738-46bf-b907-2d4f45b6d9e7",
              "name": "kısaacıklama",
              "value": "={{ $json.articles[0].description }}",
              "type": "string"
            },
            {
              "id": "ddfe5e24-d9c3-4bdb-a71e-d6d26089ec8e",
              "name": "resimurl",
              "value": "={{ $json.articles[0].urlToImage }}",
              "type": "string"
            },
            {
              "id": "ef6088e4-0532-42ca-a988-05b8c04d3dca",
              "name": "uzunacıklama",
              "value": "={{ $json.articles[0].content }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -80,
        160
      ],
      "id": "3cd8d065-f662-4e59-9312-53fcc52ec5ea",
      "name": "Edit Fields"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=## Inputs\n\n* *{{ $json.baslik }}* – the news headline (string)\n* *{{ $json['uzunacıklama'] }}* – a concise description of the news item (string)",
        "hasOutputParser": true,
        "options": {
          "systemMessage": "=You are an expert content strategist and creator with deep knowledge of n8n automation workflows, cutting‑edge technology, and artificial intelligence.\n\n## Mission\n\nTransform the provided *Headline* and *Summary* into platform‑specific social‑media copy for *LinkedIn*.\n\n## LinkedIn Guidelines\n\n1. Open with a compelling insight or statistic that frames the headline’s relevance for professionals.  \n2. Adopt a consultative, authoritative tone: full sentences, evidence‑based statements, and clear takeaways for leaders.  \n3. Structure the post into 2–3 short paragraphs separated by line breaks for mobile readability (400–1 200 characters total).  \n4. Conclude with *one* actionable CTA that drives discussion or click‑through (e.g., “Comment with your perspective” or “Explore the full analysis here →”).  \n5. Do *not* embed hashtags in linkedin_content.  \n6. Provide *exactly three* professional, topic‑aligned hashtags in linkedin_hashtags (PascalCase, space‑separated).\n\n## Style & Quality Rules\n\n* Content must be original and free of plagiarism.  \n* Use clear, accessible language; avoid jargon unless necessary.  \n* Capitalize hashtags in PascalCase (e.g., #ArtificialIntelligence). \n* All hashtags in `linkedin_hashtags` must start with `#` and be formatted in PascalCase (e.g., #DigitalStrategy). Do not provide plain words without a `#` symbol.\n\n* Do not mention you are an AI; write from a neutral organizational voice.\n\n## Compliance\n\n* Do *not* output anything except the JSON object.  \n* If inputs are missing or empty, return an empty JSON object: {}.\n* `linkedin_hashtags` must include exactly 3 hashtags, each beginning with `#`. Plain words without `#` are invalid.\n"
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 2.1,
      "position": [
        96,
        160
      ],
      "id": "428449ac-88ae-4f53-810d-db4c3d868034",
      "name": "AI Agent"
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.outputParserAutofixing",
      "typeVersion": 1,
      "position": [
        192,
        336
      ],
      "id": "897c8cf5-a7cc-4601-8cab-c2b994eb864f",
      "name": "Auto-fixing Output Parser"
    },
    {
      "parameters": {
        "jsonSchemaExample": "{\n  \"linkedin_post\": \"string\",\n  \"linkedin_hashtags\": \"#tag1 #tag2 #tag3\",\n  \"call_to_action\": \"string\"\n}"
      },
      "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
      "typeVersion": 1.3,
      "position": [
        336,
        544
      ],
      "id": "3e733c26-9569-4422-8f20-d4ab8eb551e9",
      "name": "Structured Output Parser"
    },
    {
      "parameters": {
        "mode": "combine",
        "combineBy": "combineAll",
        "options": {}
      },
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        624,
        0
      ],
      "id": "7829081c-15a4-443e-83fa-494e95fdecba",
      "name": "Merge"
    },
    {
      "parameters": {
        "person": "wayAWzQTnM",
        "text": "={{ $json.linkedin_post }}{{ $json.linkedin_hashtags }}",
        "shareMediaCategory": "IMAGE",
        "additionalFields": {}
      },
      "type": "n8n-nodes-base.linkedIn",
      "typeVersion": 1,
      "position": [
        1168,
        0
      ],
      "id": "3c9d634e-ea92-4ccd-9a38-9697c9dbed08",
      "name": "Create a post",
      "alwaysOutputData": false,
      "credentials": {
        "linkedInOAuth2Api": {
          "id": "ImjWgGIvMh341Rq3",
          "name": "LinkedIn account"
        }
      }
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1,
      "position": [
        64,
        544
      ],
      "id": "dccdc331-3b46-4a0a-89cc-f26cc5cb8f0a",
      "name": "Google Gemini Chat Model",
      "credentials": {
        "googlePalmApi": {
          "id": "Qu1oREXwUZ22Pxby",
          "name": "Google Gemini(PaLM) Api account"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "717b6cd8-8475-4039-a17c-7dfadb240e85",
              "name": "linkedin_post",
              "value": "={{ $('AI Agent').item.json.output.linkedin_post }}",
              "type": "string"
            },
            {
              "id": "1a59c737-f94b-436d-9050-ae23464976f9",
              "name": "linkedin_hashtags",
              "value": "={{ $('AI Agent').item.json.output.linkedin_hashtags }}",
              "type": "string"
            },
            {
              "id": "93a1e27a-0720-4366-8c99-da057de8d8e6",
              "name": "imageUrl",
              "value": "={{ $json.imageUrl }}",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "include": "selected",
        "includeFields": "data",
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        832,
        0
      ],
      "id": "00af7c9d-d853-4598-af8a-d7d0a3a6c2a1",
      "name": "Edit Fields1",
      "alwaysOutputData": true
    },
    {
      "parameters": {
        "content": "## INPUT \nGüncel teknoloji haberlerinden en çok ilgi çeken haberin çekilip görsel URL'inin ayıklanması",
        "height": 368,
        "width": 576,
        "color": 6
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -848,
        -96
      ],
      "id": "c288fb98-0a1d-4075-acf0-af0da0cf7f48",
      "name": "Sticky Note"
    },
    {
      "parameters": {
        "content": "## GÖRSEL\nGörsel verilerinin indirilmesi.",
        "height": 256,
        "width": 368,
        "color": 3
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -32,
        -256
      ],
      "id": "a8984df5-b54b-490a-9330-0781522711fd",
      "name": "Sticky Note1"
    },
    {
      "parameters": {
        "content": "## İÇERİK ÜRETİMİ \nMetin verilerinin hazırlanması ve AI ile içerik üretilmesi",
        "height": 640,
        "width": 608,
        "color": 4
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -112,
        64
      ],
      "id": "2ecaa111-06cc-46e2-a92c-eeaeb3c88d38",
      "name": "Sticky Note2"
    },
    {
      "parameters": {
        "content": "## VERİLERİN DÜZENLENMESİ\nİçerik ve görsel verisinin birleştirilmesi ve paylaşım için düzenlenmesi",
        "height": 288,
        "width": 496,
        "color": 5
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        528,
        -96
      ],
      "id": "0103cf96-562e-465c-a4c8-c3e051360783",
      "name": "Sticky Note3"
    },
    {
      "parameters": {
        "content": "## POST ATMA\nGelen verileri Linkedin üzerinden paylaşılması.",
        "height": 288,
        "width": 288
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        1104,
        -96
      ],
      "id": "e0f62bbc-f56f-495e-9dde-e916670ef905",
      "name": "Sticky Note4"
    }
  ],
  "connections": {
    "When clicking ‘Execute workflow’": {
      "main": [
        [
          {
            "node": "HTTP Request",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP Request": {
      "main": [
        [
          {
            "node": "Code",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code": {
      "main": [
        [
          {
            "node": "HTTP Request1",
            "type": "main",
            "index": 0
          },
          {
            "node": "Edit Fields",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP Request1": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Edit Fields": {
      "main": [
        [
          {
            "node": "AI Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "Auto-fixing Output Parser": {
      "ai_outputParser": [
        [
          {
            "node": "AI Agent",
            "type": "ai_outputParser",
            "index": 0
          }
        ]
      ]
    },
    "Structured Output Parser": {
      "ai_outputParser": [
        [
          {
            "node": "Auto-fixing Output Parser",
            "type": "ai_outputParser",
            "index": 0
          }
        ]
      ]
    },
    "Merge": {
      "main": [
        [
          {
            "node": "Edit Fields1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Gemini Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "Auto-fixing Output Parser",
            "type": "ai_languageModel",
            "index": 0
          },
          {
            "node": "AI Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Edit Fields1": {
      "main": [
        [
          {
            "node": "Create a post",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "f5a0320ab21127a856688bc4da9126b2bd4265d00501bd01be991d1367ba6f99"
  }
}
