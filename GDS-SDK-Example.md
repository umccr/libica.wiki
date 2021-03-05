### Listing files under a GDS volume

```python
from libica.openapi import libgds as gds


ica_access_token = ""  # set your token
ica_base_url = "https://aps2.platform.illumina.com"


# Construct API client config object
gds_configuration = gds.Configuration(
    host=ica_base_url,
    api_key={
        'Authorization': ica_access_token
    },
    api_key_prefix={
        'Authorization': "Bearer"
    },
)

# Debug print REST call which include token, should be commented in PRODUCTION code
# gds_configuration.debug = True


with gds.ApiClient(gds_configuration) as api_client:

    # THIS WON'T WORK
    # volume_name = "umccr-temp-data-dev"
    # output_path = "/*"

    # MUST WRAP IN THE BRACKET
    volume_name = ["umccr-temp-data-dev", ]
    output_path = ["/*", ]

    files_api = gds.FilesApi(api_client)
    try:
        page_token = None
        while True:
            file_list: gds.FileListResponse = files_api.list_files(
                volume_name=volume_name,
                path=output_path,
                page_size=1000,
                page_token=page_token,
            )

            for item in file_list.items:
                file: gds.FileResponse = item
                print(file.name)

            page_token = file_list.next_page_token
            if not file_list.next_page_token:
                break
        # end while

    except gds.ApiException as e:
        print(f"Exception when calling list_files: \n{e}")
```

### GDS SDK Doc
- https://umccr-illumina.github.io/libica/openapi/libgds/
- https://umccr-illumina.github.io/libica/libica/openapi/libgds/index.html