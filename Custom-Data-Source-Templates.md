# Adapter Management with Custom Data Source Templates

## Introduction
Historically, DeepLynx adapter development has been bottle-necked by the need to create domain objects and other data structures relating to the specific data source type before users could set up and use their newly developed adapter. For example, if a user wanted to use the P6 adapter, the DeepLynx team would first have to go into the codebase itself and provision a P6 data source structure specific to the needs of the adapter. While adding the code required for each new data source type isn't a super heavy lift, this is not a sustainable pattern, especially if third parties end up developing their own adapters for DeepLynx. The "Custom Data Source Template" feature in DeepLynx allows users to create new Data Source types without having to wait on the DeepLynx team to create a hard-coded implementation. This not only helps with the speed of the adapter implementation process, but also provides a degree of flexibility in adapter design. Any changes to the adapter's required fields can easily be reflected with a quick change to the corresponding data source template. This page is designed to show users how to leverage the new custom adapter system through both the API and the UI (the UI is under construction).

## Creating and Updating Data Source Templates

All interactions with creating Data Source Templates can be performed using the endpoint `{deepLynxURL}/containers/:containerID/data_source_templates`. In order to create a new data source template, send a POST request to this address. The body of the POST request should be an array of Data Source Templates with the following fields:

#### Adapter Template Structure
| Field Name | Description | Data Type | Required/Optional |
| ---------- | ----------- | --------- | ----------------- |
| id | Unique Identifier for the data source template. If ID is present and matches an existing data source template, the stored template will be updated. IDs are automatically added upon creation if not present in the payload. | string(UUID) | optional |
| name | The name by which the data source template will be identified. This name can be used for both human users and adapters to identify which data sources should be receiving data from which adapters. Additionally, adapters should create their service keys using the note "{name}_adapter_auth" so DeepLynx can verify that the adapter has been authorized to access the container. | string | required |
| redirect_address | The address where the adapter itself (NOT the target server) can be reached. This address will be used by DeepLynx to initiate the adapter authorization process, which gives your adapter permission to access your DeepLynx container and send data to the appropriate data source(s). | string(url) | required |
| custom_fields | This array of objects allows you to specify any additional fields beyond that users may need to supply to your adapter to make it run properly. Data is limited to the string data type for the time being. Adapters should contain parsing logic to convert the data in these fields to the expected data type. Sensitive fields, such as username and password or token, should be marked as `encrypt: true`. | [{name: string, value: string, required: boolean, encrypt: boolean}] | optional |

Below is an example payload that you might use to create two new adapter templates:

```
[
    {
        // assuming a template of this id is found, it will be replaced
        "id": "98eb71e9-2556-4309-824b-068be12650c9",
        "name": "P6",
        "redirect_address": "localhost:8181",
        "custom_fields": [
            {
                "name": "project_id", 
                // "value" can be anything, but try to include
                "value": "123", // a useful example value
                "required": true // indicates that value must be filled in
            }, {
                "name": "username",
                "value": "your_username_here",
                "required": true, // all encrypted fields are required
                "encrypted": true
            }, {
                "name": "password",
                "value": "your_password_here",
                "required": true,
                "encrypted": true
            }
        ]
    },
    {
        "name": "Windchill",
        "adapter_address": "www.windChillAdapter.com:8282",
        "custom_fields": [
            {
                "name": "token",
                "value": "123",
                "required": true,
                "encrypted": true
            }
        ]
    }
]
```

Note that templates sent in with an existing ID will be interpreted as needing to be updated. The new payload will overwrite the existing adapter template. Additionally, within the context of a container, name uniqueness will be enforced. That means that if, for example, there was already an existing template with the name "Windchill", the data source template in the above payload would overwrite the existing Windchill template.

## Listing Data Source Templates

To see the available data source templates stored on your container, you can send a GET request to the adapter template endpoint, `{deepLynxURL}/containers/:containerID/data_source_templates`. This endpoint should return an array of Data Source Templates, or an empty array if there are no existing templates in the given container. Any fields that were specified with `"encrypt": true` will have their field value returned as a hash, while any fields specified with no encryption or `"encrypt": false` will return their plaintext values.

## Importing Data Source Templates from other containers

If you have data source templates that exist in other containers which you want to re-use in a new container, you can import the existing templates in one of two ways. Via the UI, we plan to provide a drop-down menu of available data source templates to import from other containers.

Via the API, the import can be performed by listing data templates (GET `{deepLynxURL}/containers/:containerID/data_source_templates`) from one container, copying the relevant templates, and pasting them into the body of a POST request to the new container (`{deepLynxURL}/containers/:containerID/data_source_templates`). Note that any copied data source templates will overwrite existing templates of the same name/id in the new container.

## Removing Adapter Templates

Data source templates can be deleted by sending a DELETE request to `{deepLynxURL}/containers/:containerID/data_source_templates`. **If you send a DELETE request with no body, it will delete ALL data source templates in the container.**. If you only want to delete one or a few templates, send the DELETE request with a body like the following:

```
{
    "template_ids": [
        "98eb71e9-2556-4309-824b-068be12650c9",
        "87da60d8-1445-3298-713a-957ad01549b8"
    ]
}
```

Deleting data source templates from a container is an action that cannot be undone.

## Creating a "Custom" data source using a Data Source Template

Creating a custom data source is very similar to creating a data source of any other type. The primary difference is the inclusion of "template" in the config object. `template` stores a DataSourceTemplate which will dictate the structure of your data source- which fields should and should not be included. Note that custom data sources store a copy of the template instead of a reference to it. This is necessary due to the validation ramifications of changes to the initial template- if the data source template stored on the container were updated, all data sources with a reference to that template would need to be disabled and invalidated. Instead, custom source validation is determined on an individual basis using the data source's copy of the given template, and the source will not be invalidated if the container's copy of the template is changed. The UI will contain a drop-down of existing data source templates to save to the data source upon creation. Any subsequent edits to the data source template made on the data source will **NOT** be reflected on the container's copy of the template.

To create a data source via the API, you can send a payload similar to the following to this endpoint: `{deepLynxURL}/containers/:containerID/import/datasources`. Note the comments that outline some nuances in the process:
```
{
    "name": "test custom",
    "adapter_type": "custom",
    "active": true,
    "config": {
        "kind": "custom",
        "data_type": "json",
        "data_retention_days": 30,
        "raw_retention_enabled": false,
        "template": { // this dictates the structure of the config object
            "name": "P6 adapter",
            // this is the address DeepLynx will use to authorize the adapter
            "redirect_address": "localhost:8181",
            "id": "98eb71e9-2556-4309-824b-068be12650c9",
            "custom_fields": [
                {
                    "name": "project_id",
                    "value": "123",
                    "required": true
                }, {
                    "name": "username",
                    "value": "myActualUsername",
                    "required": true,
                    "encrypted": true
                }, {
                    "name": "password",
                    "value": "myActualPa$$w0rd!",
                    "required": true,
                    "encrypted": true
                }
            ]
        }
    }
}
```

Note that listing the data sources for a container will result automatically in the exclusion of **ALL** values of your custom_fields (you will only see the name, required, and encrypted for each field). In order to fetch the values of the custom fields for use in your adapter, be sure to use the `decrypted=true` query parameter by sending a GET request to this address: `{deepLynxURL}/containers/:containerID/import/datasources?decrypted=true`.