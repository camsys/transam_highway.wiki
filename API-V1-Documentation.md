# Table of Contents
1. [[General API Notes|API-V1-Documentation#general-api-notes]]
1. [[Inspections|API-V1-Documentation#inspections]]
1. [[Reference Data|API-V1-Documentation#reference-data]]
1. [[Associations|API-V1-Documentation#associations]]
1. [[Bridges|API-V1-Documentation#bridges]]
1. [[Highway Structures|API-V1-Documentation#highway-structures]]
1. [[Element Definitions|API-V1-Documentation#element-definitions]]
1. [[Defect Definitions|API-V1-Documentation#defect-definitions]]
1. [[Images|API-V1-Documentation#images]]


# General API Notes
This is an extension to [[TransAM Core API|https://github.com/camsys/transam_core/wiki/API-V1-Documentation]]. 

# Inspections
## 1. Index

### Description
Get list of inspections and related structure data

### Url
    GET api/v1/inspections
### Request
Request contains following parameters in URL:
* limit _number_ [OPTIONAL, limit the number of structures]

Example:

/api/v1/inspections?limit=10

### Response
If successful, will return data array. For example:

```
{
	"status": "success",
	"data": {
		"users": [{
			"id": 12,
			"name": "Kirun Agarwal",
			"email": "kirun.agarwal@state.co.us",
			"organization_id": 1
		}],
		"inspections": [{
			"id": GUID - PK
			"highway_structure_id": GUID
			"event_datetime": xx/xx/xxxx 
                        "object_key": XXXX99999XX
                        "weather": null,
                        "temperature": null,
                        "notes": "Date 6/4/2015 - \nTine:  11:50 AM   Temp:  66 Degrees   Weather:  High clouds, breeze",
                        "inspection_type_id": 1,
                        "inspection_type": "Regular NBI inspection",
                        "status": "final",
                        "calculated_inspection_due_date": "2015-06-03",
                        "inspector_ids": [
				{
					"id": 33
				},			
			],			
		}],
		"elements": [{
			"id": GUID - PK,
			"highway_structure_id": GUID,
			"element_definition_id":
			"parent_id" : (GUID for parent Element if this is a component)
			"inspection_id": (GUID)
			"quantity":
			"notes":
		}],
		"defects": [{
			"id": "a65eb588-5cd5-48a1-ae7c-e3e3c1793e39",
			"element_id": "aca810f2-4535-4e3c-81c1-4bde09a27078",
			"defect_definition_id": 9,
			"inspection_id": "40d91c73-39b8-4ec0-9985-d217708ca402",
			"highway_structure_id": "727aab0f-a60f-4db9-897d-66cd1ee7e9d7",
			"condition_state_1_quantity": 0.0,
			"condition_state_2_quantity": 5.0,
			"condition_state_3_quantity": 3.0,
			"condition_state_4_quantity": 0.0,
			"total_quantity": 8.0,
			"notes": "See Element 241 comments."

		}],
                "defect_locations": [
                    {
                        "id": "9cfb0c21-6abe-4943-ad96-f90f07defe8d",
                        "defect_id": "a65eb588-5cd5-48a1-ae7c-e3e3c1793e39",
                        "quantity": 2.4,
                        "location_description": "location",
                        "location_distance": 1,
                        "condition_state": "CS-2",
                        "note": "a note"
                    }
                ],
		"structures": {		
			"bridges":[{
				"id": GUID - PK, //ID for this record
				"latitude": decimal,
				"longitude": decimal,
				"object_key": string,
                                ...
                                "inspection_type_settings": [
                                    {
                                        "inspection_type_id": 3,
                                        "inspection_type": "Underwater",
                                        "object_key": string,
                                        "is_required": boolean,
                                        "frequency_months": integer
                                        "description": string
                                    }
                                ],
                                ...
			...
			}],
			(other structure/asset types):[
				{
					"object_key": string
					"id": GUID - PK
					...structure info + unique type info
				}
			]
		},
		"roadways": [
			{
				"id": GUID - PK,
				"structure_id": GUID - FK
				... all other info
			}
		],
		"bridge_conditions": [{
			"id": GUID,
			"bridge_id": GUID -FK,
			"inspection_id": GUID - FK,
			...
		}],
		"culvert_conditions": [{
			"id": GUID,
			"highway_structure_id": GUID -FK,
			"inspection_id": GUID - FK,
			...
		}],
                "ancillary_conditions: [{
			"id": GUID,
			"highway_structure_id": GUID -FK,
			"inspection_id": GUID - FK,
			...
                }],
		"images": [{
			"id": "470d513f-3fe5-4256-9dfb-32305d37e331",
			"type": "Element",
			"structure_id": "44eda472-9ce6-4ab0-afcb-b2be19b069c3",
			"feature_id": "413bf1f5-8d9b-429b-9ac5-00c989f6d856",
			"inspection_id": "18d26733-fe8b-4b59-8283-6c0b2ffec532",
			"object_key": "A75CAE0E48DI",
			"description": "Element Image",
			"latitude": null,
			"longitude": null,
			"condition_state": null,
			"is_primary": null,
			"file_name": "d7c8b234-93c8-43d1-9850-ae898ff7e8f4.JPG",
			"original_file_name": "",
			"url":,
			"constrained_url": ,
			"image_classification_id": 18,
			"direction": "",
			"datetime": "2019-09-03T10:35:58.481-04:00"			
		}],
		"documents": [{
				(like images)
				...other document info
		}],
		"streambed_profiles":[{
			"id": GUID,
			"highway_structure_id": GUID -FK,
			"inspection_id": GUID - FK,
			"date": "xx/xx/xxxx",
			"water_level": decimal
		}],
		"streambed_profile_points":[{
			"id": GUID,
			"profile_id": GUID,
			"distance": decimal,
			"value": "decimal"
		}],
		"roadbeds":[{
			"id": "62966530-46ba-45e9-a4c0-f6219b4db8b2",
			"name": "testing",
			"roadway_id": "53b20da4-094a-4314-9517-50af0b6563c3",
			"direction": "N",
			"number_of_lines": 2
            	}],
		"roadbed_lines":[{
			"id": "a58cd12d-a29c-4cea-b6b4-6f25d54645bc",
			"roadbed_id": "62966530-46ba-45e9-a4c0-f6219b4db8b2",
			"inspection_id": "b954ac09-5694-4649-8225-a2902a63d626",
			"number": 0,
			"entry": null,
			"exit": 2.0,
			"no_restriction": false,
			"does_not_exist": true
		}],
		"maintenance_items":[{
			"id": null,
			"highway_structure_id": "44eda472-9ce6-4ab0-afcb-b2be19b069c3",
			"priority": "ERF - Yellow",
			"status": "pending",
			"location": "Superstructure",
			"recommendation": "Replace or strengthen girder connections",
			"notes": "Overdue test",
			"order_date": "2019-09-03",
			"timeline": "2019-08-01",
			"date_completed": null
		}]

	}
 }
```
## 2. Update Inspection

### Description
Update a specific inspection with field data. Referenced by object_key as returned in the GET inspections response.

### Url
    PUT/PATCH api/v1/inspections/{object_key}

### Request
* content type: application/json
* sample request body:
```
{
    "inspection": {
        "id": "7663cd9e-c7a7-411b-b4c2-fa479e79020a",
        "weather": "sunny",
        "temperature": "80",
        "notes": "updated weather and temperature"
    },
    "elements": [
        {
            "id": "1a8326a4-7fe6-42ca-a5ac-ce6bb6af4843", 
            "quantity": 1234,
            "notes": "updated quantity",
            "change_type": "UPDATE"
        },
        {
            "id": "ffd90897-3570-45f8-8659-31250095a194",
            "element_definition_id": 96,
            "quantity": 170,
            "notes": "this is a new element",
            "change_type": "ADD"
        },
        {
            "id": "a7838f6a-3725-46a9-9f28-9f930e314f84",
            "change_type": "REMOVE"
        }
    ],
    "defects": [
        {
            "id": "5493f8a7-525c-4a5c-bbd1-1d8d41c4da1f",
            "condition_state_2_quantity": 28,
            "total_quantity": 28,
            "notes": "updated cs2 quantity",
            "change_type": "UPDATE"
        },
        {
            "id": "87838f6a-3725-46a9-9f28-9f930e314f84",
            "defect_definition_id": 4,
            "condition_state_1_quantity": 0,
            "condition_state_2_quantity": 11,
            "condition_state_3_quantity": 0,
            "condition_state_4_quantity": 0,
            "total_quantity": 11,
            "notes": "this is a new defect",
            "change_type": "ADD"
        },
        {
            "id": "a7838f6a-3725-46a9-9f28-9f930e314f84",
            "change_type": "REMOVE"
        }
    ],
    "defect_locations": [
        {
            "id": "9cfb0c21-6abe-4943-ad96-f90f07defe8d",
            "defect_id": "87838f6a-3725-46a9-9f28-9f930e314f84",
            "quantity": 2.4,
            "location_description": "location",
            "location_distance": 1,
            "condition_state": "CS-2",
            "note": "a note",
            "change_type": "ADD"
        }
    ],
    "bridge_condition": {
        "id": "7663cd9e-c7a7-411b-b4c2-fa479e79020a",
        "operational_status_type_id": 2,
        "change_type": "UPDATE"
    },
    "ancillary_condition": {
        "id": "32698592-8089-4cff-9c06-738043925c73",
        "approach_rail_safety_type_id": 3,
        "approach_rail_end_safety_type_id": 3,
        "ancillary_condition_type_id": 5
    },
    "streambed_profiles": [
      {
        "id": "0cff95fd-f7f3-48ae-a167-73719089ec92",
        "inspection_id": "807abef1-ba54-4bf5-b36c-0c09388af7e5",
        "highway_structure_id": "a922e4d0-4d87-4e4b-8400-3364a4a1ae22",
        "date": "2018-09-05T09:33:50",
        "water_level": 4,
        "change_type": "ADD"
      }
    ],
    "streambed_profile_points": [
      {
        "id": "d282236b-d155-406a-b076-ae30b5f06184",
        "profile_id": "0cff95fd-f7f3-48ae-a167-73719089ec92",
        "distance": 5,
        "value": 4,
        "change_type": "ADD"
      },
      {
        "id": "a68ae03e-0d22-4c78-8a55-0db1bb6b25ab",
        "profile_id": "0cff95fd-f7f3-48ae-a167-73719089ec92",
        "distance": 10,
        "value": 4,
        "change_type": "ADD"
      }
    ]
  "roadbeds":[{
    "id": "62966530-46ba-45e9-a4c0-f6219b4db8b2",
    "name": "testing",
    "roadway_id": "53b20da4-094a-4314-9517-50af0b6563c3",
    "direction": "N",
    "number_of_lines": 2,
    "change_type": "ADD"
  }],
  "roadbed_lines":[{
    "id": "a58cd12d-a29c-4cea-b6b4-6f25d54645bc",
    "roadbed_id": "62966530-46ba-45e9-a4c0-f6219b4db8b2",
    "inspection_id": "b954ac09-5694-4649-8225-a2902a63d626",
    "number": 0,
    "entry": null,
    "exit": 2.0,
    "no_restriction": false,
    "does_not_exist": true,
    "change_type": "ADD"
  }],
  "maintenance_items":[{
    "id": null,
    "highway_structure_id": "44eda472-9ce6-4ab0-afcb-b2be19b069c3",
    "priority": "ERF - Yellow",
    "status": "pending",
    "location": "Superstructure",
    "recommendation": "Replace or strengthen girder connections",
    "notes": "Overdue test",
    "order_date": "2019-09-03",
    "timeline": "2019-08-01",
    "date_completed": null,
    "change_type": "ADD"
  }]
}
```
"change_type" should be one of "ADD", "UPDATE", or "REMOVE". "ADD" requires at a minimum "id" and any other parameters that would be required if adding from the UI. "UPDATE" requires the "id". Only fields included in the request (and "updated_at") will be updated. "REMOVE" only requires "id".

For inspection and bridge_condition, the "id" fields are optional as they are uniquely identified by the object_key passed to the method, but could be included as an extra level of validation. 

### Response
Return basic data of the inspection

# Reference Data
## 1. Index

### Description
Return list of reference data

### Url
    GET api/v1/reference_data
### Request
Request contains following parameters in URL:
* limit _number_ [OPTIONAL, limit the number of structures]

Example:

/api/v1/reference_data?limit=10

### Response
If successful, will return data array. For example:

```
{
	"status": success,
	"data": {
		"associations": [
		{
			 // same as associations#index response
		}],
                "organizations": [
                {
                        "id": int - PK,
                        "name": string,
                        "short_name": string
                }],
		"structures": [
			{
				// basic structure info as in assets api
                                // for initial/basic data population
			}
		],
		"element_definitions": [{
			"id": int - PK,
			...		
		}],
		"defect_definitions": [{
			"id": int - PK,
			...
		}],
		"element_defect_definitions":[
			{
				"element_definition_id": int - FK,
				"defect_definition_id": int - FK
			}			
		],
	}
 }
```
# Associations

## 1. Index

### Description
Given association class name, return list of association data

### Url
    GET api/v1/associations

### Request
Request contains following parameters:

* class _str_ [OPTIONAL, will return all associations data if class parameter is not provided, see example 2]

Example 1:

/api/v1/associations?class=ChannelConditionType

### Response
If successful, will return association objects array. For example:

```
{
    "status": "success",
    "data": {
        "ChannelConditionType": [{
            "id": 1,
            "name": "test condition type"
        }]
    }
}
```
Example 2:

/api/v1/associations

### Response
If successful, will return all associations data. For example:

```
{
    "status": "success",
    "data": {
        "associations": {
            "ChannelConditionType": [
                {
                    "id": 1,
                    "name": "test condition type"
                }
            ],
            "BridgeAppraisalRatingType": [
                {
                    "id": 1,
                    "name": "Not Applicable",
                    "code": "N",
                    "description": null,
                    "active": true
                }
            ]
            ...
        }
    }
}

```
# Bridges
## 1. Index

### Description
Return list of bridges

### Url
    GET api/v1/bridges

### Request
Request contains following parameters in URL:
* page _number_ [OPTIONAL]
* page_size _number_ [OPTIONAL]


Example:

/api/v1/bridges?page=1&page_size=10

### Response
If successful, will return bridges data array. For example:

```
{
    "status": "success",
    "data": {
        "bridges": [{
            "object_key": "A3EL4CAAE47E",
            "guid": "3cec4054-7ad0-464e-8014-e2acce1a5d5c",
            "organization_id": 1,
            "transam_assetible_type": "HighwayStructure",
            "asset_subtype_id": 3,
            "asset_tag": "first_brdige",
            "description": "",
            "external_id": "",
            "asset_subtype": "Slab",
            "in_service_date": "01/02/2019"
        }]
    }
}
```
## 2. Show

### Description
Get bridge profile

### Url
    GET api/v1/bridges/{bridge_key}

### Request
Request contains following parameters in URL:
* bridge_key _string_ [REQUIRED]


Example:

/api/v1/bridges/A3EL4CAAE47E

### Response
If successful, will return bridges data array. For example:

```
{
    "status": "success",
    "data": {
        "bridge": {
            "object_key": "A3EL4CAAE47E",
            "guid": "3cec4054-7ad0-464e-8014-e2acce1a5d5c",
            "organization_id": 1,
            "organization": "CDOT",
            "asset_tag": "first_brdige",
            "external_id": "",
            "description": "",
            "manufacture_year": null,
            "milepoint": null,
            "latitude": null,
            "longitude": null,
            "address": "1",
            "city": null,
            "county": null,
            "state": null,
            "zip": null,
            "region": null,
            "maintenance_section": null,
            "status": null,
            "condition": null,
            "route_number": null,
            "features_intersected": null,
            "facility_carried": "",
            "location_description": null,
            "num_spans_main": null,
            "num_spans_approach": null,
            "length": null,
            "inspection_frequency": null,
            "fracture_critical_inspection_required": null,
            "fracture_critical_inspection_frequency": null,
            "underwater_inspection_required": null,
            "underwater_inspection_frequency": null,
            "other_special_inspection_required": null,
            "other_special_inspection_frequency": null,
            "border_bridge_state": null,
            "border_bridge_pcnt_responsibility": null,
            "border_bridge_structure_number": null,
            "is_temporary": null,
            "inspection_date": null,
            "fracture_critical_inspection_date": null,
            "underwater_inspection_date": null,
            "other_special_inspection_date": null,
            "route_signing_prefix_id": 1,
            "route_signing_prefix": "Interstate",
            "operational_status_type_id": 1,
            "operational_status_type": "Open",
            "main_span_material_type_id": null,
            "main_span_material_type": null,
            "main_span_design_construction_type_id": null,
            "main_span_design_construction_type": null,
            "approach_spans_material_type_id": null,
            "approach_spans_material_type": null,
            "approach_spans_design_construction_type_id": null,
            "approach_spans_design_construction_type": null,
            "deck_condition_rating_type_id": null,
            "deck_condition_rating_type": null,
            "superstructure_condition_rating_type_id": null,
            "superstructure_condition_rating_type": null,
            "substructure_condition_rating_type_id": null,
            "substructure_condition_rating_type": null,
            "channel_condition_type_id": null,
            "channel_condition_type": null,
            "structural_appraisal_rating_type_id": null,
            "structural_appraisal_rating_type": null,
            "deck_geometry_appraisal_rating_type_id": null,
            "deck_geometry_appraisal_rating_type": null,
            "underclearance_appraisal_rating_type_id": null,
            "underclearance_appraisal_rating_type": null,
            "waterway_appraisal_rating_type_id": null,
            "waterway_appraisal_rating_type": null,
            "approach_alignment_appraisal_rating_type_id": null,
            "approach_alignment_appraisal_rating_type": null,
            "strahnet_designation_type_id": null,
            "strahnet_designation_type": null,
            "deck_structure_type_id": null,
            "deck_structure_type": null,
            "wearing_surface_type_id": null,
            "wearing_surface_type": null,
            "membrane_type_id": null,
            "membrane_type": null,
            "deck_protection_type_id": null,
            "deck_protection_type": null,
            "scour_critical_bridge_type_id": null,
            "scour_critical_bridge_type": null
        }
    }
}
```
## 3. Create

### Description
Create bridge

### Url
    POST api/v1/bridges

### Request
Request contains following parameters:
* bridge[organization_id] _number_ [REQUIRED]
* bridge[asset_subtype_id] _number_ [REQUIRED]
* bridge[asset_tag] _string_ [REQUIRED]
* bridge[purchase_cost] _number_ [REQUIRED]
* bridge[purchased_new] _boolean_ [REQUIRED]
* bridge[purchase_date] _string_ [REQUIRED]
* bridge[in_service_date] _string_ [REQUIRED]

Example:

/api/v1/bridges

### Response
If successful, will return bridges data array (see response in Bridges#Show). 

## 4. Update

### Description
Update bridge

### Url
    PATCH/PUT api/v1/bridges/{bridge_key}

### Request
Request must contain following parameters in URL:
* bridge_key _string_ [REQUIRED]

Request can contain following parameters:
* bridge[organization_id] _number_ 
* bridge[asset_subtype_id] _number_ 
* bridge[asset_tag] _string_ 
* bridge[purchase_cost] _number_ 
* bridge[purchased_new] _boolean_ 
* bridge[purchase_date] _string_ 
* bridge[in_service_date] _string_ 
* bridge[facility_carried] _string_
* bridge[operational_status_type_id,
* bridge[main_span_material_type_id,
* bridge[main_span_design_construction_type_id] _number_ 
* bridge[approach_spans_material_type_id] _number_ 
* bridge[approach_spans_design_construction_type_id] _number_ 
* bridge[num_spans_main] _number_ 
* bridge[num_spans_approach] _number_ 
* bridge[deck_condition_rating_type_id] _number_ 
* bridge[superstructure_condition_rating_type_id] _number_ 
* bridge[substructure_condition_rating_type_id] _number_ 
* bridge[channel_condition_type_id] _number_ 
* bridge[structural_appraisal_rating_type_id] _number_ 
* bridge[deck_geometry_appraisal_rating_type_id] _number_ 
* bridge[underclearance_appraisal_rating_type_id] _number_ 
* bridge[waterway_appraisal_rating_type_id] _number_ 
* bridge[approach_alignment_appraisal_rating_type_id] _number_ 
* bridge[border_bridge_state] _string_ 
* bridge[border_bridge_pcnt_responsibility] _number_ 
* bridge[border_bridge_structure_number] _number_ 
* bridge[strahnet_designation_type_id] _number_ 
* bridge[deck_structure_type_id] _number_ 
* bridge[wearing_surface_type_id] _number_ 
* bridge[membrane_type_id] _number_ 
* bridge[deck_protection_type_id] _number_ 
* bridge[scour_critical_bridge_type_id] _number_ 

Example:

/api/v1/bridges/A3EL4CAAE47E

### Response
If successful, will return bridges data array (see response in Bridges#Show). 

## 5. Destroy

### Description
Destroy bridge record

### Url
   DELETE api/v1/bridges/{bridge_key}

### Request
Request must contain following parameters in URL:
* bridge_key _string_ [REQUIRED]

Example:

/api/v1/bridges/A3EL4CAAE47E

### Response
If successful, will return following:
```
{
    "status": "success",
    "data": {}
}
``` 

# Highway Structures
## 1. Index

### Description
Return list of highway structures

### Url
    GET api/v1/highway_structures

Example:

/api/v1/highway_structures

### Response
If successful, will return data array. For example:

```
{
    "status": "success",
    "data": {
        "highway_structures": [{
                "object_key": "A45D606CL2GI",
                "guid": "3cec4054-7ad0-464e-8014-e2acce1a5d5c",
                "organization_id": 1,
                "transam_assetible_type": "HighwayStructure",
                "asset_subtype_id": 2,
                "asset_tag": "TEST_ASSET_TAG",
                "description": "Test Description",
                "external_id": null,
                "latitude": 30.11111,
                "longitude": -101.1111,
                "asset_subtype": "Beam",
                "in_service_date": "01/26/2019"
            }]
    }
}
```
# Element Definitions
## 1. Index

### Description
Return list of element definitions

### Url
    GET api/v1/element_definitions

Example:

/api/v1/element_definitions

### Response
If successful, will return data array. For example:

```
{
    "status": "success",
    "data": {
        "element_definitions": [{
                "id": 1,
                "number": 12,
                "long_name": "test long name",
                "short_name": "test short name",
                "description": "test description.",
                "assembly_type_id": null,
                "element_material_id": 9,
                "element_classification_id": 1,
                "quantity_unit": "sq feet",
                "assembly_type": null,
                "element_material": "Decks",
                "element_classification": "NBE"
            }]
    }
}
```
# Defect Definitions
## 1. Index

### Description
Return list of defect definitions

### Url
    GET api/v1/defect_definitions

Example:

/api/v1/defect_definitions

### Response
If successful, will return data array. For example:

```
{
    "status": "success",
    "data": {
        "defect_definitions": [{
                "id": 1,
                "number": 1000,
                "long_name": "test long name",
                "short_name": "test short name",
                "description": "test description."
            }]
    }
}
```
# Images
## Notes
TransAM Highway extends the TransAM Core [Images API](https://github.com/camsys/transam_core/wiki/Images). 

## 1. Index
### Response
If successful, will return an image array containing additional Highway specific fields.

```
{
    "status": "success",
    "data": {
        "images": [
           {
                "id": "5349ef60-ed3b-4bfd-927b-f4aed46c899b",
                "type": "Inspection",
                "structure_id": "f9d54606-c8e9-404f-bf92-ab101388d9e4",
                "feature_id": null,
                "inspection_id": "f9d54606-c8e9-404f-bf92-ab101388d9e4",
                "object_key": "A745L9ALJC00",
                "description": "",
                "latitude": 38.83,
                "longitude": -108.801,
                "condition_state": "CS-2",
                "is_primary": true,
                "file_name": "ae580fde-2b53-4b4b-9329-ba0f3a0d5f7b.jpg",
                "original_file_name": "thumb_rust.jpg",
                "url": "http://transam-cdot-simsa-dev-s3.camsys-apps.com.s3.amazonaws.com/image_uploads/A745L9ALJC00/ae580fde-2b53-4b4b-9329-ba0f3a0d5f7b.jpg",
                "constrained_url": "http://transam-cdot-simsa-dev-s3.camsys-apps.com.s3.amazonaws.com/image_uploads/A745L9ALJC00/constrained_ae580fde-2b53-4b4b-9329-ba0f3a0d5f7b.jpg",
                "image_classification_id": 18,
                "direction": "SE",
                "datetime": "2019-08-29T17:53:00.000-04:00"
            }
       ]
    }
}
```
"url" contains a copy of the original file while "constrained_url" contains an image that has been proportionally resized so its greatest dimension is no greater than 1200 pixels.

## 2. Create

### Request
The request supports the following additional optional parameters in the POST Body:

* id _string_ [OPTIONAL] (guid)
* type _string_ [OPTIONAL] (HighwayStructure|Inspection|Element|Defect|DefectLocation)
* feature_id _string_ [OPTIONAL] (guid)
* inspection_id _string_ [OPTIONAL] (guid)
* structure_id _string_ [OPTIONAL] (guid)
* is_primary _bool_ [OPTIONAL]
* direction _string_ [OPTIONAL] (N NE E SE S SW W NW)
* condition_state _string_ [OPTIONAL]
* datetime _ISO formatted string_ [OPTIONAL]

If you explicitly specify an id, then the guid of the create image will be set to that id.

If you explicitly specify a “type” of "DefectLocation", “Defect”, “Element”, “Inspection”, or “HighwayStructure”, then the new image will be associated with the object referenced by “feature_id”, “feature_id”, “feature_id”, “inspection_id”, or “structure_id” respectively.

If “type” is missing or not one of the above types, then the code will try to infer the object from the endpoint url e.g. /api/v1/highway_structures/\<object key\>/images or  /api/v1/inspections/\<object key\>/images.

For "DefectLocation", “Defect” and “Element”, any “image_classification_id” parameter will be overridden and the classification forced to "DefectLocation", “Defect” or “Element”.

datetime must be in one of two formats: "YYYY-MM-DD HH:mm" or "YYYY-MM-DD hh:mm tt". That is, the time can be in either 24-hour or am/pm format.

## 3. Update

### Request
The request supports the following additional optional parameters in the POST Body:

* is_primary _bool_ [OPTIONAL]
* direction _string_ [OPTIONAL] (N NE E SE S SW W NW)
* condition_state _string_ [OPTIONAL]
* datetime _ISO formatted string_ [OPTIONAL]



***

***

***
