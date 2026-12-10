# Minimal Descriptor Document

[The previous page](./overview.md) showed the overall syntax and structure of a data product descriptor document. The data product descriptor document structure is long and complex so this page just describes the minimal set of fields it must contain while the following pages give more details about specific objects. 

## Data Product Descriptor Entity
The root object in any data product descriptor document is the [Data Product Descriptor Entity](../specifications/dpds/1.1.0.md#data-product-descriptor-entity). The [Info Object](../specifications/dpds/1.1.0.md#info-object) contains tha genarl info related to the data product while the [Interface Components Object](../specifications/dpds/1.1.0.md#internal-components-object) contains all its public interfaces.

![dpds-info-object](../images/dpds-info-object.svg)

### Fields
Only three fields of the [Data Product Descriptor Entity](../specifications/dpds/1.1.0.md#data-product-descriptor-entity) are mandatory: `dataProductDescriptor`, `info` and `interfaceComponents.outputPorts`. 

- `dataProductDescriptor` (**string:version**): This indicates the version of the DADS this document is using, e.g. “1.0.0”. Using this field tools can check that the document correctly adheres to the specification.
- `info` ([Info Object](../specifications/dpds/1.1.0.md#info-object)): This provides general information about the data product (like its description and contact information) but the only mandatory fields are `fullyQualifiedName`, `name`, `version`, `domain` and `owner`.
	- `fullyQualifiedName` (**string:fqn**): This is the unique universal identifier of the data product.  It MUST be a URN of the form `urn:dpds:{mesh-namespace}:dataproducts:{product-name}:{product-major-version}`. It's RECOMMENDED to use as `mesh-namespace` your company's domain name in reverse dot notation (ex. `com.company-xyz`) in order to ensure that the `fullyQualifiedName` is a unique universal idetifier as REQUIRED.
	- `version` (**string:version**): this is the <a href="https://semver.org/spec/v2.0.0.html" target="_blank">semantic version number</a> of the data product (not to be confused with the `dataProductDescriptor` version above).
	- `domain` (**string**): This is the domain to which the data product belongs.
	- `owner` ([Owner Object](../specifications/dpds/1.1.0.md#owner-object)): This is a collection of information related to the data product's owner. The only mandatory field is the `id` of the owner, usually his or her corporate mail address.
	- `team` ([Team Object](../specifications/dpds/1.1.0.md#team-object)): This is the team responsible for the data product, with its members and their roles. It is optional and available since DPDS 1.1.0. See [Data Product Team](#data-product-team) below.
- `interfaceComponents` ([Interface Components Object](../specifications/dpds/1.1.0.md#interfaceComponentsObject)): This is a collection of all ports exposed by the data product (i.e. input, output, etc). The only mandatory field is `outputPorts` which contains the list of all output ports of the data product.
	- `outputPorts` (**array of** [Output Port Component](../specifications/dpds/1.1.0.md#outputPortComponent)): These are the output ports exposed by the data product.

### Example
The following example shows a minimal data product descriptor document:

```json
{
	"dataProductDescriptor": "1.0.0",
	"info": {
		"fullyQualifiedName": "urn:dpds:com.company-xyz:dataproducts:tripExecution:1",
		"name": "tripExecution",
		"version": "1.2.3",
		"domain": "Transport Management",
		"owner": {
			"id": "john.doe@company-xyz.com",
			"name": "John Doe"
		}
	},
	"interfaceComponents": {
			"outputPorts": []
		}
}
```

This data product is not very useful because it defines no output ports (it does not expose any data). [The next page](./interface.md) remedies that.

## Data Product Team
Since DPDS 1.1.0 the [Info Object](../specifications/dpds/1.1.0.md#info-object) can describe, in the optional `team` field, the team responsible for the data product and the role each member plays (owner, data steward, technical owner, etc.). The [Team Object](../specifications/dpds/1.1.0.md#team-object) has the same structure as the `team` object of the Bitol <a href="https://bitol-io.github.io/open-data-contract-standard/latest/team/" target="_blank">Open Data Contract Standard (ODCS) :octicons-link-external-24:</a> and <a href="https://bitol-io.github.io/open-data-product-standard/latest/team/" target="_blank">Open Data Product Standard (ODPS) :octicons-link-external-24:</a>, so the same block can be reused in a data contract.

### Fields
- `id` (**string**): The identifier of the team, usually the one the team has in the organization's directory or catalog.
- `name` (**string**): The human readable name of the team.
- `members` (**array of** [Team Member Object](../specifications/dpds/1.1.0.md#team-member-object)): The members of the team. The only mandatory field of a member is `username`, usually his or her corporate mail address. Other fields are `name`, `role`, `dateIn` and `dateOut` (dates in the `YYYY-MM-DD` format), `replacedByUsername` and `description`.

The `role` is free text. The values `owner`, `data steward`, `technical owner` and `business owner` are recommended, and tools compare roles case-insensitively. The `owner` field stays mandatory: if no member has the owner's `id` as `username`, the owner is an implicit member of the team with role `owner`.

### Example
The following example adds a team to the minimal data product descriptor document:

```json
{
	"dataProductDescriptor": "1.1.0",
	"info": {
		"fullyQualifiedName": "urn:dpds:com.company-xyz:dataproducts:tripExecution:1",
		"name": "tripExecution",
		"version": "1.2.3",
		"domain": "Transport Management",
		"owner": {
			"id": "john.doe@company-xyz.com",
			"name": "John Doe"
		},
		"team": {
			"id": "transport-management",
			"name": "Transport Management Team",
			"members": [
				{
					"username": "john.doe@company-xyz.com",
					"role": "owner"
				},
				{
					"username": "jane.smith@company-xyz.com",
					"role": "data steward",
					"dateIn": "2026-01-10"
				}
			]
		}
	},
	"interfaceComponents": {
			"outputPorts": []
		}
}
```

## Trip Execution Data Product Descriptor
This is the <a href="https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/examples/minimal.dpd.json" target="_blank">minimal descriptor document :fontawesome-brands-github:</a> of the [Trip Execution Data Product](./example.md). You can read it on GitHub or cut and paste the content of the JSON file to <a href="https://jsoncrack.com/editor" target="_blank">JSON Crack :octicons-link-external-24:</a> for more interactive visualization.

## Summary
This page has shown that:

- Every data product descriptor document must contain a root object with at least the fields `dataProductDescriptor`, `info` and `interfaceComponents.outputPorts`.
- Since DPDS 1.1.0 the optional `info.team` field describes the team responsible for the data product and the roles of its members.

[The next page](./interface.md) describes the contents of the `interfaceComponents` field so ports can be added to the above minimal snippet.
