To post mock data to CouchDB, use a variation of this command:

    curl -X POST "${url}/points/_bulk_docs" \
      -H "Accept: application/json" \
      -H "Content-Type: application/json" \ 
      -d "$(jq '{docs: [.[]]}' missoula.json)"
