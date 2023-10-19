Sync User to Client Function

## Overview

The `syncUser2Client` function is a PHP function designed to synchronize user data to client data within the context of WHMCS hooks. It is part of a custom module that provides two-way data synchronization between users and clients.

## Functionality

### Data Comparison

The function begins by comparing the user's email, first name, and last name to the corresponding data in the WHMCS `vars` parameter. If any changes are detected, the synchronization process begins.

### Logging

The function logs various events during the synchronization process using the `logModuleCall` function. These logs provide essential information about the synchronization steps, errors, and success.

### Client Search and Update

If changes are detected, the function uses the user's old email to search for the corresponding client ID in the WHMCS database. It performs this search using the local API.

Once the client is found, the function prepares the data required to update the client's information. It includes the client ID, first name, last name, and email.

### Outcome Handling

After updating the client data, the function checks if the update was successful. If successful, it logs the "Client Update Success" event. If an error occurs during the update, the function logs the "Client Update Failed" event.

### No Changes Detected

If no changes are detected in the user's data, the function logs a "Sync Ended" event and ends the hook, indicating that no further action is necessary.

## Usage

This function is part of the hooks.php file which registers and implements as a WHMCS hook and called whenever user data is edited, triggering two-way synchronization with client data.

## Authors

- ByteBlend

## License

This function is part of a custom WHMCS module. Please refer to the module's licensing and usage terms for details.

For more details and configuration options, please refer to the module's documentation.

For questions and support, feel free to contact the author or maintainers of the module.