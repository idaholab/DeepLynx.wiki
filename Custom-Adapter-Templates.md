# Adapter Management with Custom Adapter Templates

## Introduction
Historically, DeepLynx adapter development has been bottle-necked by the need to create domain objects and other data structures relating to the specific adapter type before users could set up and use their newly developed adapter. For example, if a user wanted to use the P6 adapter, the DeepLynx team would first have to go into the codebase itself and provision a P6 data source structure specific to the needs of the adapter. While adding the code required for each new data source type isn't a super heavy lift, this is not a sustainable pattern, especially if third parties end up developing their own adapters. The "Custom Adapter Template" feature in DeepLynx allows users to create new Data Source types without having to wait on the DeepLynx team to create a hard-coded implementation. This not only helps with the speed of the adapter implementation process, but also provides a degree of flexible in adapter design. Any changes to the adapter's required fields can easily be reflected with a quick change to the adapter template. This page is designed to show users how to leverage the new custom adapter system through both the API and the UI (UI under construction).

## Creating and Updating Adapter Templates

All interactions with creating Adapter Templates can be performed using the endpoint `{deepLynxURL}/containers/:containerID/adapter_templates`. In order to create a new adapter template, send a POST request to this address. The body of the POST request should be an Adapter Template or an array of Adapter Templates with the following fields:

#### Adapter Template Structure
| Field Name | Description | Data Type | Required/Optional |
| ---------- | ----------- | --------- | ----------------- |
| id | Unique Identifier for the adapter template. If ID is present and matches an existing adapter template, the template will be updated. IDs are automatically added upon creation if not present in the payload. | string(UUID) | optional |
| name | The name by which the adapter template will be identified. Adapters should use this name (or ID) to search for relevant adapters within the container to send data to. Additionally, adapters should create their service keys using the note "{name}_adapter_auth" so DeepLynx can verify that the adapter has been authorized to access the container. | string | required |
| adapter_address | The address where the adapter itself (NOT the target server) can be reached. This address will be used by DeepLynx to initiate the adapter authorization process, which gives your adapter permission to access your DeepLynx container and send it data. | string(url) | required |
| include_project_id | This boolean is used to specify whether "project_id" will be a required field for data sources using this adapter template. | boolean | required |
| auth_method | This field indicates whether your adapter requires basic (username/password) authentication, or token-based authentication. These are the credentials that will be used to access the product's target server and pull its data to be pushed into DeepLynx. | string('basic' or 'token') | required |
| additional_fields | This array of objects allows you to specify any additional fields beyond projectID and those used for authentication that users may need to supply to your adapter to make it run properly. Data is limited to the string data type for the time being. Adapters should contain parsing logic to convert the data in these fields to the expected data type. | [{name: string, required: string}] | optional |

Below is an example payload that you might use to create two new adapter templates:

```
[
    {
        // assuming an adapter template of this id is found, the existing adapter template will be replaced with this one
        "id": "98eb71e9-2556-4309-824b-068be12650c9",
        "name": "P6",
        "adapter_address": "localhost:8181",
        "include_project_id": true, // sources of this type will require input to the "project_id" field
        "auth_method": "basic", // sources of this type will use username and password to authenticate
        "additional_fields": [
            {
                "name": "test", "required": true // sources of this type will require input to the "test" field
            }
        ]
    },
    {
        "name": "Windchill",
        "adapter_address": "www.windChillAdapter.com:8282",
        "include_project_id": false, // sources of this type do not require the "project_id" field
        "auth_method": "token" // sources of this type will use bearer tokens to authorize
    }
]
```

Note that adapters sent in with an existing ID will be interpreted as needing to be updated. The new payload will overwrite the existing adapter template. Additionally, within the context of a container, name uniqueness will be enforced. That means that if, for example, there was already an existing adapter template with the name "Windchill", the adapter template in the above payload would overwrite the existing Windchill adapter template.

## Listing Adapter Templates

To see the available adapter templates on your container, you can send a GET request to the adapter template endpoint, `{deepLynxURL}/containers/:containerID/adapter_templates`. This endpoint should return an array of Adapter Templates, or an empty array if there are no existing adapter templates in the given container. If there are existing adapter templates, they will be returned in an array similar to the one above.

## Importing Adapter Templates from other containers

If you have adapter templates that exist in other containers which you want to re-use in a new container, you can import the existing adapter templates in one of two ways. Via the UI, we plan to provide a drop-down menu of available adapter templates to import from other containers.

Via the API, adapter templates can be imported by listing adapter types (GET `{deepLynxURL}/containers/:containerID/adapter_templates`) from one container, copying the relevant adapter templates, and pasting them into the body of a POST request to the new container (`{deepLynxURL}/containers/:containerID/adapter_templates`). Note that any copied adapter templates will overwrite existing templates of the same name in the new container.

## Removing Adapter Templates

Adapter templates can be deleted by sending a DELETE request to `{deepLynxURL}/containers/:containerID/adapter_templates`. **If you send a DELETE request with no body, it will delete ALL adapter templates in the container.**. If you only want to delete one or a few adapter templates, send the DELETE request with a body like the following:

```
{
    "adapter_ids": [
        "98eb71e9-2556-4309-824b-068be12650c9" // this can be any number of UUIDs for the adapters you want to delete.
    ]
}
```

Deleting adapter templates is an action that cannot be undone.

## Creating a "Custom" data source using an Adapter Template

Creating a custom data source is very similar to creating a data source of any other data type. The primary difference is the inclusion of "template" in the config. `template` stores an AdapterTemplate which will dictate the structure of your data source- which fields should and should not be included. Note that custom data sources store a copy of the adapter template instead of a reference to it. This is necessary due to the validation ramifications of changes to the initial adapter template- if the adapter template were updated, all sources with a reference to that template would need to be disabled and invalidated. Instead, custom source validation is determined on an individual basis using the local copy of the give adapter template, and the source will not be invalidated if the container's copy of the adapter template is changed. The UI will contain a drop-down of existing adapter templates to choose from and save the selected template to the data source upon creation. Changing the selected adapter template will be disabled when editing a custom source in the UI.

To create a data source via the API, you can send a payload similar to the following. Note the comments that outline some nuances in the process:
```
{
  "name": "test custom",
  "adapter_type": "custom",
  "active": true,
  "config": {
      "template": { // this dictates the structure of the rest of the config
          "name": "P6",
          "adapter_address": "localhost:8181",
          "include_project_id": "true",
          "auth_method": "token",
          "additional_fields": [
              {"name": "test", "required": true},
              {"name": "optional", "required": true}
          ]
      },
      "server_address": "www.p6.com", // address of the target server
      "project_id": "123", // this field is required when `include_project_id` is true
      "token": "abc123", // if auth_method were "token", you would instead include "username" and "password" fields
      "additional_fields": {
          "test": "extra test field" // any fields with names not specified in the template are not allowed
          // note the absence of the optional field
      }
  }
}
```