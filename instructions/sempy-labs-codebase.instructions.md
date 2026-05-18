---
applyTo: "**"
---

# sempy_labs Codebase Reference

Auto-generated inventory of all public functions in `semantic-link-labs/src/sempy_labs`.
Use this as a quick reference so you do not need to re-scan the source.


### `_a_lib_info.py`
- `find_lib_folder(pkg_folder: Path) -> Path`
- `download_and_extract_package(package_name: str, version: str, target_dir: Path) -> Path`
- `download_and_load_nuget_package(package_name, version, target_dir: Path = None, load_assembly = True)`
- `is_assembly_loaded(name: str) -> bool`
- `init_dotnet()`
- `load_pkg(name, version)`

### `_ai.py`
- `optimize_semantic_model(dataset: str, workspace: Optional[str] = None)`
- `generate_aggs(dataset: str, table_name: str, columns: Union[str, List[str]], workspace: Optional[str] = None, lakehouse_workspace: Optional[str] = None)`

### `_authentication.py`
- `_get_headers(token_provider: TokenCredential, audience: Literal['pbi', 'storage', 'azure', 'graph', 'asazure', 'keyvault'] = 'azure')` — Generates headers for an API request.
- `service_principal_authentication(key_vault_uri: str, key_vault_tenant_id: str, key_vault_client_id: str, key_vault_client_secret: str)` — Establishes an authentication via Service Principal.
- `__init__(credential: ClientSecretCredential)`
- `from_aad_application_key_authentication(cls, tenant_id: str, client_id: str, client_secret: str) -> 'ServicePrincipalTokenProvider'` — Generates the ServicePrincipalTokenProvider, providing the Service Principal information.
- `from_azure_key_vault(cls, key_vault_uri: str, key_vault_tenant_id: str, key_vault_client_id: str, key_vault_client_secret: str) -> 'ServicePrincipalTokenProvider'` — Generates the ServicePrincipalTokenProvider, providing the Azure Key Vault details.
- `get_token(*scopes, **kwargs) -> AccessToken` — Gets a token for the specified scopes.
- `_get_fully_qualified_scope(scope: str, region: Optional[str] = None) -> str` — Resolve to fully qualified scope if Fabric short-handed scope is given.

### `_capacities.py`
- `_add_sll_tag(payload, tags)`
- `create_fabric_capacity(capacity_name: str, azure_subscription_id: str, resource_group: str, region: str, sku: str, admin_members: str | List[str], tags: Optional[dict] = None, **kwargs)` — This function creates a new Fabric capacity within an Azure subscription.
- `list_vcores() -> pd.DataFrame`
- `get_capacity_resource_governance(capacity_name: str)`
- `suspend_fabric_capacity(capacity_name: str, azure_subscription_id: str, resource_group: str)` — This function suspends a Fabric capacity.
- `resume_fabric_capacity(capacity_name: str, azure_subscription_id: str, resource_group: str)` — This function resumes a Fabric capacity.
- `delete_embedded_capacity(capacity_name: str, azure_subscription_id: str, resource_group: str)` — This function deletes a Power BI Embedded capacity.
- `delete_premium_capacity(capacity: str | UUID, **kwargs)` — This function deletes a Power BI Premium capacity.
- `delete_fabric_capacity(capacity_name: str, azure_subscription_id: str, resource_group: str)` — This function deletes a Fabric capacity.
- `update_fabric_capacity(capacity_name: str, azure_subscription_id: str, resource_group: str, sku: Optional[str] = None, admin_members: Optional[str | List[str]] = None, tags: Optional[dict] = None)` — This function updates a Fabric capacity's properties.
- `check_fabric_capacity_name_availablility(capacity_name: str, azure_subscription_id: str, region: str, **kwargs) -> bool` — This function updates a Fabric capacity's properties.
- `create_resource_group(azure_subscription_id: str, resource_group: str, region: str, **kwargs)` — This function creates a resource group in a region within an Azure subscription.
- `list_skus_for_capacity(capacity: str, azure_subscription_id: str, resource_group: str) -> pd.DataFrame` — Lists eligible SKUs for a Microsoft Fabric resource.
- `list_skus(azure_subscription_id: str) -> pd.DataFrame` — Lists eligible SKUs for Microsoft Fabric resource provider.
- `list_subscriptions() -> pd.DataFrame` — Gets all subscriptions for a tenant.
- `get_subscription(azure_subscription_id: str) -> pd.DataFrame` — Gets details about a specified subscription.
- `_resolve_subscription_name_and_id(azure_subscription: str | UUID) -> Tuple[str, UUID]`
- `list_tenants() -> pd.DataFrame` — Gets the tenants for your account.
- `create_or_update_resource_group(azure_subscription_id: str, resource_group: str, region: str)` — Creates or updates a resource group.
- `create_storage_account(azure_subscription_id: str, resource_group: str, storage_account: str, region: str)` — Asynchronously creates a new storage account with the specified parameters. If an account is already created and a subse
- `list_storage_accounts(azure_subscription_id: str, resource_group: Optional[str] = None) -> pd.DataFrame` — Lists all the storage accounts available under the subscription (or resource group). Note that storage keys are not retu
- `check_resource_group_existence(azure_subscription_id: str, resource_group: str) -> bool` — Checks whether a resource group exists.
- `list_resource_groups(azure_subscription_id: str, filter: Optional[str] = None, top: Optional[int] = None) -> pd.DataFrame` — Lists all resource groups within a subscription.
- `get_resource_group(azure_subscription_id: str, resource_group: str) -> pd.DataFrame` — Gets details about a specified resource group.
- `list_capacities() -> pd.DataFrame` — Shows the capacities and their properties.

### `_capacity_migration.py`
- `_migrate_settings(source_capacity: str, target_capacity: str)`
- `migrate_workspaces(source_capacity: str, target_capacity: str, workspaces: Optional[str | List[str]] = None)` — This function migrates the workspace(s) from one capacity to another capacity.
- `migrate_capacities(azure_subscription_id: str, resource_group: str | dict, capacities: Optional[str | List[str]] = None, use_existing_rg_for_A_sku: bool = True, p_sku_only: bool = True, **kwargs)` — This function creates new Fabric capacities for given A or P sku capacities and reassigns their workspaces to the newly 
- `_migrate_capacity_settings(source_capacity: str, target_capacity: str)` — This function migrates a capacity's settings to another capacity.
- `_migrate_disaster_recovery_settings(source_capacity: str, target_capacity: str)` — This function migrates a capacity's disaster recovery settings to another capacity.
- `_migrate_access_settings(source_capacity: str, target_capacity: str)` — This function migrates the access settings from a source capacity to a target capacity.
- `_migrate_notification_settings(source_capacity: str, target_capacity: str)` — This function migrates the notification settings from a source capacity to a target capacity.
- `_migrate_delegated_tenant_settings(source_capacity: str, target_capacity: str)` — This function migrates the delegated tenant settings from a source capacity to a target capacity.
- `_migrate_spark_settings(source_capacity: str | UUID, target_capacity: str | UUID)` — This function migrates a capacity's spark settings to another capacity.
- `migrate_fabric_trial_capacity(azure_subscription_id: str, resource_group: str, source_capacity: str, target_capacity: str, target_capacity_sku: str = 'F64', target_capacity_admin_members: Optional[str | List[str]] = None, **kwargs)` — This function migrates a Fabric trial capacity to a Fabric capacity. If the 'target_capacity' does not exist, it is crea
- `remove_empty_workloads(data)`

### `_catalog.py`
- `_list_endorsements_or_favorites(type: str = 'endorsements')`
- `list_endorsements() -> pd.DataFrame` — Lists all endorsed items.
- `list_favorites() -> pd.DataFrame` — Lists all favorite items.

### `_clear_cache.py`
- `clear_cache(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Clears the cache of a semantic model.
- `backup_semantic_model(dataset: str | UUID, file_path: str, allow_overwrite: bool = True, apply_compression: bool = True, workspace: Optional[str | UUID] = None, password: Optional[str] = None)` — `Backs up <https://learn.microsoft.com/azure/analysis-services/analysis-services-backup>`_ a semantic model to the ADLS 
- `restore_semantic_model(dataset: str, file_path: str, allow_overwrite: bool = True, ignore_incompatibilities: bool = True, force_restore: bool = False, workspace: Optional[str | UUID] = None, password: Optional[str] = None)` — `Restores <https://learn.microsoft.com/power-bi/enterprise/service-premium-backup-restore-dataset>`_ a semantic model ba
- `copy_semantic_model_backup_file(source_workspace: str, target_workspace: str, source_file_name: str, target_file_name: str, storage_account: str, source_file_system: str = 'power-bi-backup', target_file_system: str = 'power-bi-backup')` — Copies a semantic model backup file (.abf) from an Azure storage account to another location within the Azure storage ac
- `list_backups(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of backup files contained within a workspace's ADLS Gen2 storage account.
- `list_storage_account_files(storage_account: str, container: str = 'power-bi-backup') -> pd.DataFrame` — Shows a list of files within an ADLS Gen2 storage account.

### `_connections.py`
- `delete_connection(connection: str | UUID)` — Delete a connection.
- `delete_connection_role_assignment(connection: str | UUID, role_assignment_id: UUID)` — Delete the specified role assignment for the connection.
- `resolve_connection_id(connection: str | UUID) -> UUID`
- `list_connection_role_assignments(connection: str | UUID) -> pd.DataFrame` — Returns a list of connection role assignments.
- `list_connections() -> pd.DataFrame` — Lists all available connections.
- `list_item_connections(item: Optional[str | UUID] = None, type: Optional[str] = None, workspace: Optional[str | UUID] = None, **kwargs) -> pd.DataFrame` — Shows the list of connections that the specified item is connected to.
- `list_supported_connection_types(gateway: Optional[str | UUID] = None, show_all_creation_methods: bool = False) -> pd.DataFrame`
- `create_cloud_connection(name: str, server_name: str, database_name: str, user_name: str, password: str, privacy_level: str, connection_encryption: Literal['Encrypted', 'Any', 'NotEncrypted'] = 'NotEncrypted', skip_test_connection: bool = False)` — Creates a shared cloud connection.
- `create_on_prem_connection(name: str, gateway: str | UUID, server_name: str, database_name: str, credentials: str, privacy_level: str, connection_encryption: Literal['Encrypted', 'Any', 'NotEncrypted'] = 'NotEncrypted', skip_test_connection: bool = False)` — Creates an on-premises connection.
- `create_vnet_connection(name: str, gateway: str | UUID, server_name: str, database_name: str, user_name: str, password: str, privacy_level: str, connection_encryption: Literal['Encrypted', 'Any', 'NotEncrypted'] = 'NotEncrypted', skip_test_connection: bool = False)` — Creates a virtual network gateway connection.

### `_copilot.py`
- `_parse_skills()` — Parse skills.md to extract intent-override rules.
- `_build_function_registry()` — Introspect sempy_labs and its submodules to build a registry of public
- `chat()`
- `_add_module(mod, import_path)`

### `_dashboards.py`
- `list_dashboards(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the dashboards within a workspace.

### `_data_access_security.py`
- `list_data_access_roles(item: str | UUID, type: str, workspace: Optional[str | UUID] = None, view: Literal['Rules', 'MicrosoftEntraMembers', 'FabricItemMembers'] = 'Rules') -> pd.DataFrame` — Returns a list of OneLake roles.

### `_data_pipelines.py`
- `list_data_pipelines(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the data pipelines within a workspace.
- `create_data_pipeline(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric data pipeline.
- `delete_data_pipeline(name: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric data pipeline.
- `get_data_pipeline_definition(name: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True) -> dict | pd.DataFrame` — Obtains the definition of a data pipeline.

### `_dataflows.py`
- `list_dataflows(workspace: Optional[str | UUID] = None)` — Shows a list of all dataflows which exist within a workspace.
- `assign_workspace_to_dataflow_storage(dataflow_storage_account: str, workspace: Optional[str | UUID] = None)` — Assigns a dataflow storage account to a workspace.
- `list_dataflow_storage_accounts() -> pd.DataFrame` — Shows the accessible dataflow storage accounts.
- `list_upstream_dataflows(dataflow: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of upstream dataflows for the specified dataflow.
- `resolve_dataflow_name_and_id_and_generation(dataflow: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[str, UUID, str]`
- `get_dataflow_definition(dataflow: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True) -> dict` — Obtains the definition of a dataflow. This supports Gen1, Gen2 and Gen 2 CI/CD dataflows.
- `upgrade_dataflow(dataflow: str | UUID, workspace: Optional[str | UUID] = None, new_dataflow_name: Optional[str] = None, new_dataflow_workspace: Optional[str | UUID] = None)` — Creates a Dataflow Gen2 CI/CD item based on the mashup definition from an existing Gen1/Gen2 dataflow. After running thi
- `create_dataflow(name: str, workspace: Optional[str | UUID] = None, description: Optional[str] = None, definition: Optional[dict] = None)` — Creates a native Fabric Dataflow Gen2 CI/CD item.
- `discover_dataflow_parameters(dataflow: str | UUID, workspace: str | UUID) -> pd.DataFrame` — Retrieves all parameters defined in the specified Dataflow.

### `_dax.py`
- `evaluate_dax_impersonation(dataset: str | UUID, dax_query: str, user_name: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Runs a DAX query against a semantic model using the `REST API <https://learn.microsoft.com/en-us/rest/api/power-bi/datas
- `get_dax_query_dependencies(dataset: str | UUID, dax_string: str | List[str], put_in_memory: bool = False, show_vertipaq_stats: bool = True, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Obtains the columns on which a DAX query depends, including model dependencies. Shows Vertipaq statistics (i.e. Total Si
- `get_dax_query_memory_size(dataset: str | UUID, dax_string: str, workspace: Optional[str | UUID] = None) -> int` — Obtains the total size, in bytes, used by all columns that a DAX query depends on.
- `_dax_perf_test(dataset: str, dax_queries: dict, clear_cache_before_run: bool = False, refresh_type: Optional[str] = None, rest_time: int = 2, workspace: Optional[str] = None) -> Tuple[pd.DataFrame, dict]` — Runs a performance test on a set of DAX queries.
- `_dax_perf_test_bulk(mapping: dict, clear_cache_before_run: bool = False, refresh_type: Optional[str] = None, rest_time: int = 2)` — mapping is something like this:

### `_daxformatter.py`
- `_format_dax(expressions: str | List[str], skip_space_after_function_name: bool = False, metadata: Optional[List[dict]] = None) -> List[str]`

### `_delta_analyzer.py`
- `get_parquet_file_infos(path)`
- `delta_analyzer(table_name: str, approx_distinct_count: bool = True, export: bool = False, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, column_stats: bool = True, skip_cardinality: bool = True, schema: Optional[str] = None, visualize: bool = True) -> Dict[str, pd.DataFrame]` — Analyzes a delta table and shows the results in dictionary containing a set of 5 dataframes. If 'export' is set to True,
- `_display_delta_analyzer_ui(dataframes: Dict[str, pd.DataFrame], table_name: str, schema: Optional[str] = None) -> None` — Renders an interactive HTML dashboard for delta analyzer results.
- `get_delta_table_history(table_name: str, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, schema: Optional[str] = None) -> pd.DataFrame` — Returns the history of a delta table as a pandas dataframe.
- `_fmt_int(v) -> str`
- `_fmt_float(v) -> str`
- `_fmt_pct(v) -> str`
- `_fmt_bytes(v) -> str`
- `_fmt_val(col: str, v) -> str`
- `_is_text_col(df: pd.DataFrame, col: str) -> bool`
- `camel_to_title(text)`

### `_delta_analyzer_history.py`
- `delta_analyzer_history(table_name: str, schema: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Analyzes the transaction log for a specified delta table and shows the results in dataframe.  One row per data modificat

### `_dictionary_diffs.py`
- `color_text(text, color_code)`
- `stringify(payload)`
- `extract_top_level_group(path)`
- `get_by_path(obj, path)` — Navigate into nested dict/list based on a dot/bracket path like: a.b[1].c
- `deep_diff(d1, d2, path = '')`
- `diff_parts(d1, d2)`
- `build_path_map(parts)`

### `_documentation.py`
- `list_all_items(workspaces: Optional[str | List[str]] = None)`
- `data_dictionary(dataset: str, workspace: Optional[str | None] = None)`
- `get_calc_column_expression(table_name, column_name)`

### `_domains.py`
- `list_domains() -> pd.DataFrame` — Returns a list of all the tenant's domains.

### `_eventhouses.py`
- `create_eventhouse(name: str, definition: Optional[dict], description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric eventhouse.
- `list_eventhouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the eventhouses within a workspace.
- `delete_eventhouse(name: str, workspace: Optional[str | UUID] = None)` — Deletes a Fabric eventhouse.
- `get_eventhouse_definition(eventhouse: str | UUID, workspace: Optional[str | UUID] = None, return_dataframe: bool = False) -> dict | pd.DataFrame` — Gets the eventhouse definition.

### `_external_data_shares.py`
- `create_external_data_share(item_name: str, item_type: str, paths: str | List[str], recipient: str, workspace: Optional[str | UUID] = None)` — Creates an external data share for a given path or list of paths in the specified item.
- `revoke_external_data_share(external_data_share_id: UUID, item_name: str, item_type: str, workspace: Optional[str | UUID] = None)` — Revokes the specified external data share. Note: This action cannot be undone.
- `list_external_data_shares_in_item(item_name: str, item_type: str, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of the external data shares that exist for the specified item.
- `delete_external_data_share(external_data_share_id: UUID, item: str | UUID, item_type: str, workspace: Optional[str | UUID] = None)` — Deletes the specified external data share.

### `_gateways.py`
- `list_gateways() -> pd.DataFrame` — Returns a list of all gateways the user has permission for, including on-premises, on-premises (personal mode), and virt
- `resolve_gateway_id(gateway: str | UUID) -> UUID`
- `delete_gateway(gateway: str | UUID)` — Deletes a gateway.
- `list_gateway_role_assigments(gateway: str | UUID) -> pd.DataFrame` — Returns a list of gateway role assignments.
- `delete_gateway_role_assignment(gateway: str | UUID, role_assignment_id: UUID)` — Delete the specified role assignment for the gateway.
- `resolve_gateway_member_id(gateway: str | UUID, gateway_member: str | UUID) -> UUID`
- `delete_gateway_member(gateway: str | UUID, gateway_member: str | UUID)` — Delete gateway member of an on-premises gateway.
- `list_gateway_members(gateway: str | UUID) -> pd.DataFrame` — Lists gateway members of an on-premises gateway.
- `create_vnet_gateway(name: str, capacity: str | UUID, inactivity_minutes_before_sleep: int, number_of_member_gateways: int, subscription_id: str, resource_group: str, virtual_network: str, subnet: str)` — Creates a virtual network gateway.
- `update_on_premises_gateway(gateway: str | UUID, allow_cloud_connection_refresh: Optional[bool] = None, allow_custom_connectors: Optional[bool] = None, load_balancing_setting: Optional[str] = None)` — Updates an on-premises gateway.
- `update_vnet_gateway(gateway: str | UUID, capacity: str | UUID, inactivity_minutes_before_sleep: Optional[int] = None, number_of_member_gateways: Optional[int] = None)` — Updates a virtual network gateway.
- `bind_semantic_model_to_gateway(dataset: str | UUID, gateway: str | UUID, workspace: Optional[str | UUID] = None, data_source_object_ids: Optional[List[UUID]] = None)` — Binds the specified dataset from the specified workspace to the specified gateway.

### `_generate_semantic_model.py`
- `create_blank_semantic_model(dataset: str, compatibility_level: int = 1702, workspace: Optional[str | UUID] = None, overwrite: bool = True)` — Creates a new blank semantic model (no tables/columns etc.).
- `create_semantic_model_from_bim(dataset: str, bim_file: dict, workspace: Optional[str | UUID] = None)` — Creates a new semantic model based on a Model.bim file.
- `update_semantic_model_from_bim(dataset: str | UUID, bim_file: dict, workspace: Optional[str | UUID] = None)` — Updates a semantic model definition based on a Model.bim file.
- `deploy_semantic_model(source_dataset: str, source_workspace: Optional[str | UUID] = None, target_dataset: Optional[str] = None, target_workspace: Optional[str | UUID] = None, refresh_target_dataset: bool = True, overwrite: bool = False, perspective: Optional[str] = None, filters: Optional[dict] = None)` — Deploys a semantic model based on an existing semantic model.
- `get_semantic_model_bim(dataset: str | UUID, workspace: Optional[str | UUID] = None, save_to_file_name: Optional[str] = None) -> dict` — Extracts the Model.bim file for a given semantic model.
- `get_semantic_model_definition(dataset: str | UUID, format: str = 'TMSL', workspace: Optional[str | UUID] = None, return_dataframe: bool = True) -> pd.DataFrame | dict | List` — Extracts the semantic model definition.
- `get_semantic_model_size(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Gets size of the semantic model in bytes.

### `_get_connection_string.py`
- `get_connection_string(item: str | UUID, type: Literal['Lakehouse', 'Warehouse', 'SQLEndpoint'], workspace: Optional[str | UUID] = None, guest_tenant_id: Optional[UUID] = None, private_link_type: Optional[str] = None) -> str` — Returns the SQL connection string of the specified item.

### `_git.py`
- `connect_workspace_to_azure_dev_ops(organization_name: str, project_name: str, repository_name: str, branch_name: str, directory_name: str, workspace: Optional[str | UUID] = None)` — Connects a workspace to an Azure DevOps git repository.
- `connect_workspace_to_github(owner_name: str, repository_name: str, branch_name: str, directory_name: str, connection_id: UUID, source: str = 'ConfiguredConnection', workspace: Optional[str | UUID] = None)` — Connects a workspace to a GitHub git repository.
- `disconnect_workspace_from_git(workspace: Optional[str | UUID] = None)` — Disconnects a workspace from a git repository.
- `get_git_status(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Obtains the Git status of items in the workspace, that can be committed to Git.
- `get_git_connection(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Obtains the Git status of items in the workspace, that can be committed to Git.
- `initialize_git_connection(workspace: Optional[str | UUID] = None) -> str` — Initializes a connection for a workspace that is connected to Git.
- `commit_to_git(comment: str, item_ids: UUID | List[UUID] = None, workspace: Optional[str | UUID] = None)` — Commits all or a selection of items within a workspace to Git.
- `update_from_git(remote_commit_hash: str, conflict_resolution_policy: str, workspace_head: Optional[str] = None, allow_override: bool = False, workspace: Optional[str | UUID] = None)` — Updates the workspace with commits pushed to the connected branch.
- `get_my_git_credentials(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the user's Git credentials configuration details.
- `update_my_git_credentials(source: str, connection_id: Optional[UUID] = None, workspace: Optional[str | UUID] = None)` — Updates the user's Git credentials configuration details.

### `_graphQL.py`
- `list_graphql_apis(workspace: Optional[str | UUID]) -> pd.DataFrame` — Shows the Graph QL APIs within a workspace.
- `create_graphql_api(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a GraphQL API.

### `_helper_functions.py`
- `_build_url(url: str, params: dict) -> str` — Build the url with a list of parameters
- `_encode_user(user: str) -> str`
- `create_abfss_path(lakehouse_id: UUID, lakehouse_workspace_id: UUID, delta_table_name: Optional[str] = None, schema: Optional[str] = None) -> str` — Creates an abfss path for a delta table in a Fabric lakehouse.
- `create_abfss_path_from_path(lakehouse_id: UUID, workspace_id: UUID, file_path: str) -> str`
- `_get_default_file_path() -> str`
- `_split_abfss_path(path: str) -> Tuple[UUID, UUID, str]`
- `format_dax_object_name(table: str, column: str) -> str` — Formats a table/column combination to the 'Table Name'[Column Name] format.
- `create_relationship_name(from_table: str, from_column: str, to_table: str, to_column: str) -> str` — Formats a relationship's table/columns into a fully qualified name.
- `resolve_report_id(report: str | UUID, workspace: Optional[str | UUID] = None) -> UUID` — Obtains the ID of the Power BI report.
- `resolve_report_name(report_id: UUID, workspace: Optional[str | UUID] = None) -> str` — Obtains the name of the Power BI report.
- `delete_item(item: str | UUID, type: str, workspace: Optional[str | UUID] = None) -> None` — Deletes an item from a Fabric workspace.
- `create_folder_if_not_exists(folder: str | PathLike, workspace: Optional[str | UUID] = None) -> UUID`
- `create_item(name: str, type: str, description: Optional[str] = None, definition: Optional[dict] = None, workspace: Optional[str | UUID] = None, folder: Optional[str | PathLike] = None)` — Creates an item in a Fabric workspace.
- `copy_item(item: str | UUID, type: str, target_name: Optional[str] = None, source_workspace: Optional[str | UUID] = None, target_workspace: Optional[str | UUID] = None, overwrite: bool = False, keep_existing_bindings: bool = False)` — Copies an item (with its definition) from one location to another location.
- `is_base64(s)`
- `decode_payload(payload)`
- `get_item_definition(item: str | UUID, type: str, workspace: Optional[str | UUID] = None, return_dataframe: bool = False, decode: bool = True, format: Optional[str] = None) -> dict | pd.DataFrame` — Gets a Fabric item's defintion.
- `_get_item_definition(item: str | UUID, type: str, workspace: Optional[str | UUID] = None, format: Optional[str] = None, return_dataframe: bool = True, decode: bool = True)`
- `resolve_lakehouse_name_and_id(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> Tuple[str, UUID]`
- `resolve_dataset_name_and_id(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[str, UUID]`
- `resolve_dataset_id(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> UUID` — Obtains the ID of the semantic model.
- `resolve_dataset_name(dataset_id: UUID, workspace: Optional[str | UUID] = None) -> str` — Obtains the name of the semantic model.
- `resolve_lakehouse_name(lakehouse_id: Optional[UUID] = None, workspace: Optional[str | UUID] = None) -> str` — Obtains the name of the Fabric lakehouse.
- `resolve_lakehouse_id(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> UUID` — Obtains the ID of the Fabric lakehouse.
- `get_direct_lake_sql_endpoint(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> UUID` — Obtains the SQL Endpoint ID of the semantic model.
- `generate_embedded_filter(filter: str) -> str` — Converts the filter expression to a filter expression which can be used by a Power BI embedded URL.
- `save_as_delta_table(dataframe, delta_table_name: str, write_mode: str, merge_schema: bool = False, schema: Optional[dict] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Saves a pandas or spark dataframe as a delta table in a Fabric lakehouse.
- `language_validate(language: str)` — Validateds that the language specified exists within the supported langauges.
- `resolve_workspace_id(workspace: Optional[str | UUID] = None) -> UUID`
- `resolve_workspace_name(workspace_id: Optional[UUID] = None, throw_error: bool = True) -> str`
- `resolve_workspace_name_and_id(workspace: Optional[str | UUID] = None) -> Tuple[str, str]` — Obtains the name and ID of the Fabric workspace.
- `resolve_item_id(item: str | UUID, type: Optional[str] = None, workspace: Optional[str | UUID] = None) -> UUID`
- `resolve_item_name_and_id(item: str | UUID, type: Optional[str] = None, workspace: Optional[str | UUID] = None) -> Tuple[str, UUID]`
- `resolve_item_name(item_id: UUID, workspace: Optional[str | UUID] = None) -> str`
- `_extract_json(dataframe: pd.DataFrame) -> dict`
- `_conv_b64(file, json_dumps: bool = True)`
- `_decode_b64(file, format: Optional[str] = 'utf-8')`
- `is_default_semantic_model(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> bool` — Identifies whether a semantic model is a default semantic model.
- `resolve_item_type(item_id: UUID, workspace: Optional[str | UUID] = None) -> str` — Obtains the item type for a given Fabric Item Id within a Fabric workspace.
- `resolve_dataset_from_report(report: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[UUID, str, UUID, str]` — Obtains the basic semantic model properties from which the report's data is sourced.
- `_add_part(target_dict, path, payload)`
- `resolve_workspace_capacity(workspace: Optional[str | UUID] = None) -> Tuple[UUID, str]` — Obtains the capacity Id and capacity name for a given workspace.
- `get_capacity_id(workspace: Optional[str | UUID] = None) -> UUID` — Obtains the Capacity Id for a given workspace.
- `get_capacity_name(workspace: Optional[str | UUID] = None) -> str` — Obtains the capacity name for a given workspace.
- `resolve_capacity_name(capacity_id: Optional[UUID] = None) -> str` — Obtains the capacity name for a given capacity Id.
- `resolve_capacity_id(capacity: Optional[str | UUID] = None, **kwargs) -> UUID` — Obtains the capacity Id for a given capacity name.
- `retry(sleep_time: int, timeout_error_message: str)`
- `lro(client, response, status_codes: Optional[List[str]] = [200, 202], sleep_time: Optional[int] = 1, return_status_code: bool = False, job_scheduler: bool = False)`
- `pagination(client, response)`
- `graph_pagination(response, headers)`
- `resolve_deployment_pipeline_id(deployment_pipeline: str | UUID) -> UUID` — Obtains the Id for a given deployment pipeline.
- `_get_adls_client(account_name)`
- `_get_blob_client(workspace_id: UUID, item_id: UUID)`
- `resolve_warehouse_id(warehouse: str | UUID, workspace: Optional[str | UUID]) -> UUID` — Obtains the Id for a given warehouse.
- `get_language_codes(languages: str | List[str])`
- `_get_azure_token_credentials(key_vault_uri: str, key_vault_tenant_id: str, key_vault_client_id: str, key_vault_client_secret: str, audience: str = 'https://management.azure.com/.default') -> Tuple[str, str, dict]`
- `convert_to_alphanumeric_lowercase(input_string)`
- `resolve_environment_id(environment: str | UUID, workspace: Optional[str | UUID] = None) -> UUID` — Obtains the environment Id for a given environment.
- `_make_clickable(val)`
- `convert_to_friendly_case(text: str) -> str` — Converts a string of pascal/camel/snake case to business-friendly case.
- `resolve_notebook_id(notebook: str | UUID, workspace: Optional[str | UUID] = None) -> UUID` — Obtains the notebook Id for a given notebook.
- `generate_guid()`
- `_get_column_aggregate(table_name: str, column_name: str | List[str] = 'RunId', lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, function: str = 'max', default_value: int = 0, schema_name: Optional[str] = None) -> int | Dict[str, int]`
- `_validate_weight(weight: float)`
- `_create_spark_dataframe(df: pd.DataFrame)`
- `_make_list_unique(my_list)`
- `_get_partition_map(dataset: str, workspace: Optional[str | UUID] = None) -> pd.DataFrame`
- `_show_chart(spec, title)`
- `_process_and_display_chart(df, title, widget)`
- `_convert_data_type(input_data_type: str) -> str`
- `_is_valid_uuid(guid: str)` — Validates if a string is a valid GUID in version 4
- `_get_fabric_context_setting(name: str)`
- `get_tenant_id()`
- `_base_api(request: str, client: str = 'fabric', method: str = 'get', payload: Optional[str] = None, status_codes: Optional[int] = 200, uses_pagination: bool = False, lro_return_json: bool = False, lro_return_status_code: bool = False, lro_return_df: bool = False, headers: Optional[dict] = None)`
- `_create_dataframe(columns: dict) -> pd.DataFrame`
- `_update_dataframe_datatypes(dataframe: pd.DataFrame, column_map: dict)` — Updates the datatypes of columns in a pandas dataframe based on a column map.
- `_print_success(item_name, item_type, workspace_name, action = 'created')`
- `_pure_python_notebook() -> bool`
- `_create_spark_session()`
- `_get_delta_table(path: str) -> str`
- `_read_delta_table(path: str, to_pandas: bool = True, to_df: bool = False, columns = None)`
- `_read_delta_table_history(path) -> pd.DataFrame`
- `_delta_table_row_count(path: str) -> int`
- `_run_spark_sql_query(query)`
- `_mount(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, verbose: bool = False) -> str` — Mounts a lakehouse to a notebook if it is not already mounted. Returns the local path to the lakehouse.
- `_get_or_create_workspace(workspace: str, capacity: Optional[str | UUID] = None, description: Optional[str] = None) -> Tuple[str, UUID]`
- `_get_or_create_lakehouse(lakehouse: str, workspace: Optional[str | UUID] = None, description: Optional[str] = None) -> Tuple[str, UUID]`
- `_get_or_create_warehouse(warehouse: str, workspace: Optional[str | UUID] = None, description: Optional[str] = None) -> Tuple[str, UUID]`
- `_xml_to_dict(element)`
- `file_exists(file_path: str) -> bool` — Check if a file exists in the given path.
- `generate_number_guid()`
- `get_url_content(url: str)`
- `generate_hex(length: int = 10) -> str` — Generate a random hex string of the specified length. Used for generating IDs for report objects (page, visual, bookmark
- `get_jsonpath_value(data, path, default = None, remove_quotes = False, fix_true: bool = False)`
- `set_json_value(payload: dict, json_path: str, json_value: str | dict | List)`
- `remove_json_value(path: str, payload: dict, json_path: str, verbose: bool = True)`
- `_get_url_prefix() -> str`
- `get_pbi_token_headers()`
- `get_model_id(item_id: UUID, prefix: str = None, headers: dict = None)`
- `normalize_filter(f, alias = None)` — Normalize a user-supplied filter expression.
- `_table_ref(schema_name, entity_name)` — Return a fully-qualified, safely quoted table reference.
- `to_delta_table_name(name: str, max_length: int = 128) -> str` — Convert an arbitrary string into a Fabric Lakehouse-safe Delta table name.
- `get_type_mapping(pure_python)`
- `build_schema(schema_dict, type_mapping, use_arrow = True)`
- `decorator(func)`
- `get_token(scopes: str, claims: Optional[str] = None, tenant_id: Optional[str] = None, enable_cae: bool = False, **kwargs) -> AccessToken`
- `wrapper(*args, **kwargs)`
- `get_expr(col)`
- `get_token(*scopes, **kwargs) -> AccessToken`

### `_item_recovery.py`
- `list_recoverable_items(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of `recoverable <https://learn.microsoft.com/fabric/admin/item-recovery>`_ items (soft-deleted items whic
- `resolve_recoverable_item_id(item: str | UUID, type: Optional[str], workspace: Optional[str | UUID] = None) -> Tuple[str, str, str, str]`
- `recover_item(item: str | UUID, type: Optional[str] = None, workspace: Optional[str | UUID] = None) -> dict` — Recovers a soft-deleted item in the specified workspace.
- `permanently_delete_item(item: str | UUID, type: Optional[str] = None, workspace: Optional[str | UUID] = None) -> dict` — Permanently deletes a soft-deleted item in the specified workspace. This action cannot be undone.

### `_items.py`
- `bulk_export_items(item_id: Optional[UUID | List[UUID]] = None, item_type: Optional[str | List[str]] = None, workspace: Optional[str | UUID] = None) -> dict` — Bulk export item definitions from the workspace.
- `bulk_import_items(definition_parts: dict[List], workspace: Optional[str | UUID] = None, allow_pairing_by_name: bool = False) -> dict` — Bulk import item definitions into the workspace.

### `_job_scheduler.py`
- `list_item_job_instances(item: str | UUID, type: Optional[str] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of job instances for the specified item.
- `_get_item_job_instance(url: str) -> pd.DataFrame`
- `list_item_schedules(item: str | UUID, type: Optional[str] = None, job_type: str = 'DefaultJob', workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Get scheduling settings for one specific item.
- `run_on_demand_item_job(item: str | UUID, type: Optional[str] = None, job_type: str = 'DefaultJob', workspace: Optional[str | UUID] = None)` — Run on-demand item job instance.
- `create_item_schedule_cron(item: str | UUID, type: str, start_date_time: str, end_date_time: str, local_time_zone: str, job_type: str = 'DefaultJob', interval_minutes: int = 10, enabled: bool = True, workspace: Optional[str | UUID] = None)` — Create a new schedule for an item based on a `chronological time <https://learn.microsoft.com/rest/api/fabric/core/job-s
- `create_item_schedule_daily(item: str | UUID, type: str, start_date_time: str, end_date_time: str, local_time_zone: str, times: List[str], job_type: str = 'DefaultJob', enabled: bool = True, workspace: Optional[str | UUID] = None)` — Create a new daily schedule for an item.
- `create_item_schedule_weekly(item: str | UUID, type: str, start_date_time: str, end_date_time: str, local_time_zone: str, times: List[str], weekdays: List[str], job_type: str = 'DefaultJob', enabled: bool = True, workspace: Optional[str | UUID] = None)` — Create a new daily schedule for an item.
- `cancel_item_job_instance(item: str | UUID, job_instance_id: UUID, type: str, workspace: Optional[str | UUID] = None)` — Cancel an item's job instance.

### `_kql_querysets.py`
- `list_kql_querysets(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the KQL querysets within a workspace.
- `create_kql_queryset(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a KQL queryset.
- `delete_kql_queryset(kql_queryset: str | UUID, workspace: Optional[str | UUID] = None, **kwargs)` — Deletes a KQL queryset.

### `_kusto.py`
- `_get_kusto_headers(cluster_uri: str) -> dict`
- `query_kusto(query: str, kql_database: str | UUID, workspace: Optional[str | UUID] = None, language: str = 'kql') -> pd.DataFrame` — Runs a KQL query against a KQL database.
- `query_workspace_monitoring(query: str, workspace: Optional[str | UUID] = None, language: str = 'kql') -> pd.DataFrame` — Runs a query against the Fabric workspace monitoring database. Workspace monitoring must be enabled on the workspace to 

### `_labels.py`
- `list_item_labels(workspace: Optional[Union[str, UUID]] = None) -> pd.DataFrame` — List all items within a workspace and shows their sensitivity labels.

### `_list_functions.py`
- `get_object_level_security(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the object level security for the semantic model.
- `list_tables(dataset: str | UUID, workspace: Optional[str | UUID] = None, extended: bool = False) -> pd.DataFrame` — Shows a semantic model's tables and their properties.
- `list_annotations(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a semantic model's annotations and their properties.
- `list_columns(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a semantic model's columns and their properties.
- `list_lakehouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the lakehouses within a workspace.
- `list_datamarts(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the datamarts within a workspace.
- `update_item(item_type: str, current_name: str, new_name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates the name/description of a Fabric item.
- `list_user_defined_functions(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the user-defined functions within a semantic model.
- `list_relationships(dataset: str | UUID, workspace: Optional[str | UUID] = None, extended: bool = False) -> pd.DataFrame` — Shows a semantic model's relationships and their properties.
- `list_kpis(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a semantic model's KPIs and their properties.
- `list_semantic_model_objects(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of semantic model objects.
- `list_shortcuts(lakehouse: Optional[str] = None, workspace: Optional[str | UUID] = None, path: Optional[str] = None) -> pd.DataFrame` — Shows all shortcuts which exist in a Fabric lakehouse and their properties.
- `list_reports_using_semantic_model(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of all the reports which use a given semantic model. This is limited to the reports which are in the same w
- `list_report_semantic_model_objects(dataset: str | UUID, workspace: Optional[str | UUID] = None, extended: bool = False) -> pd.DataFrame` — Shows a list of semantic model objects (i.e. columns, measures, hierarchies) used in all reports which feed data from
- `list_semantic_model_object_report_usage(dataset: str | UUID, workspace: Optional[str | UUID] = None, include_dependencies: bool = False, extended: bool = False) -> pd.DataFrame` — Shows a list of semantic model objects and how many times they are referenced in all reports which rely on this semantic
- `list_server_properties(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists the `properties <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.serverproperty?view=analysisser
- `list_semantic_model_errors(dataset: str | UUID, workspace: Optional[str | UUID]) -> pd.DataFrame` — Shows a list of a semantic model's errors and their error messages (if they exist).
- `list_synonyms(dataset: str | UUID, workspace: Optional[str] = None)`
- `parse_value(text)`

### `_managed_private_endpoints.py`
- `create_managed_private_endpoint(name: str, target_private_link_resource_id: UUID, target_subresource_type: str, request_message: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a managed private endpoint.
- `list_managed_private_endpoints(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the managed private endpoints within a workspace.
- `delete_managed_private_endpoint(managed_private_endpoint: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric managed private endpoint.
- `list_managed_private_endpoint_fqdns(managed_private_endpoint: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of fully qualified domain names (FQDNs) associated with the specified managed private endpoint.

### `_mirrored_databases.py`
- `list_mirrored_databases(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the mirrored databases within a workspace.
- `create_mirrored_database(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric mirrored database.
- `delete_mirrored_database(mirrored_database: str, workspace: Optional[str | UUID] = None)` — Deletes a mirrored database.
- `get_mirroring_status(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None) -> str` — Get the status of the mirrored database.
- `get_tables_mirroring_status(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the mirroring status of the tables.
- `start_mirroring(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None)` — Starts the mirroring for a database.
- `stop_mirroring(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None)` — Stops the mirroring for a database.
- `get_mirrored_database_definition(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True) -> dict` — Obtains the mirrored database definition.
- `update_mirrored_database_definition(mirrored_database: str | UUID, mirrored_database_content: dict, workspace: Optional[str | UUID] = None)` — Updates an existing notebook with a new definition.

### `_mirrored_warehouses.py`
- `list_mirrored_warehouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the mirrored warehouses within a workspace.

### `_ml_experiments.py`
- `list_ml_experiments(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the ML experiments within a workspace.
- `create_ml_experiment(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric ML experiment.
- `delete_ml_experiment(name: str, workspace: Optional[str | UUID] = None)` — Deletes a Fabric ML experiment.

### `_model_auto_build.py`
- `model_auto_build(dataset: str, file_path: str, workspace: Optional[str] = None, lakehouse: Optional[str] = None, lakehouse_workspace: Optional[str] = None)` — Dynamically generates a semantic model based on an Excel file template.

### `_model_bpa.py`
- `run_model_bpa(dataset: str | UUID, rules: Optional[pd.DataFrame] = None, workspace: Optional[str] = None, export: bool = False, return_dataframe: bool = False, extended: bool = False, language: Optional[str] = None, check_dependencies: bool = True, **kwargs)` — Displays an HTML visualization of the results of the Best Practice Analyzer scan for a semantic model.
- `map_language(language, language_list)`
- `translate_using_po(rule_file)`
- `translate_using_spark(rule_file)`

### `_model_bpa_bulk.py`
- `run_model_bpa_bulk(rules: Optional[pd.DataFrame] = None, extended: bool = False, language: Optional[str] = None, workspace: Optional[str | UUID | List[str | UUID]] = None, skip_models: Optional[str | List[str]] = ['ModelBPA', 'Fabric Capacity Metrics'], skip_models_in_workspace: Optional[dict] = None)` — Runs the semantic model Best Practice Analyzer across all semantic models in a workspace (or all accessible workspaces).
- `create_model_bpa_semantic_model(dataset: Optional[str] = icons.model_bpa_name, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Dynamically generates a Direct Lake semantic model based on the 'modelbparesults' delta table which contains the Best Pr
- `dyn_connect()`
- `get_expr(table_name, calculation)`

### `_model_bpa_rules.py`
- `model_bpa_rules(dependencies: Optional[pd.DataFrame] = None, **kwargs) -> pd.DataFrame` — Shows the default rules for the semantic model BPA used by the run_model_bpa function.

### `_model_dependencies.py`
- `get_measure_dependencies(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows all dependencies for all measures in a semantic model.
- `get_model_calc_dependencies(dataset: str | UUID, workspace: Optional[str] = None) -> pd.DataFrame` — Shows all dependencies for all objects in a semantic model.
- `measure_dependency_tree(dataset: str | UUID, measure_name: str, workspace: Optional[str | UUID] = None)` — Prints a measure dependency tree of all dependent objects for a measure in a semantic model.

### `_mounted_data_factories.py`
- `list_mounted_data_factories(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of mounted data factories from the specified workspace.
- `get_mounted_data_factory_definition(mounted_data_factory: str | UUID, workspace: Optional[str | UUID] = None) -> dict` — Returns the specified MountedDataFactory public definition.
- `delete_mounted_data_factory(mounted_data_factory: str | UUID, workspace: Optional[str | UUID])` — Deletes the specified mounted data factory.

### `_notebooks.py`
- `_get_notebook_definition_base(notebook_name: str, workspace: Optional[str | UUID] = None, format: Optional[str] = None) -> pd.DataFrame`
- `get_notebook_type(notebook_name: str, workspace: Optional[str | UUID] = None) -> str`
- `get_notebook_definition(notebook_name: str, workspace: Optional[str | UUID] = None, decode: bool = True, format: Optional[str] = None) -> str` — Obtains the notebook definition.
- `import_notebook_from_web(notebook_name: str, url: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None, overwrite: bool = False, folder: Optional[str | PathLike] = None)` — Creates a new notebook within a workspace based on a Jupyter notebook hosted in the web.
- `create_notebook(name: str, notebook_content: str, type: str = 'py', description: Optional[str] = None, workspace: Optional[str | UUID] = None, format: Optional[str] = None, folder: Optional[str | PathLike] = None)` — Creates a new notebook with a definition within a workspace.
- `update_notebook_definition(name: str, notebook_content: str, workspace: Optional[str | UUID] = None, format: Optional[str] = None)` — Updates an existing notebook with a new definition.
- `list_notebooks(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the notebooks within a workspace.
- `search_notebooks(search_string: str, notebook: Optional[str | UUID] = None, workspace: Optional[str | UUID | List[str | UUID]] = None) -> pd.DataFrame` — Searches notebooks within a workspace or across multiple workspaces for a given search string.

### `_one_lake_integration.py`
- `export_model_to_onelake(dataset: str | UUID, workspace: Optional[str | UUID] = None, destination_lakehouse: Optional[str] = None, destination_workspace: Optional[str] = None)` — Exports a semantic model's tables to delta tables in the lakehouse. Creates shortcuts to the tables if a lakehouse is sp

### `_onelake.py`
- `get_onelake_settings(workspace: Optional[str | UUID] = None)` — Obtains the workspace OneLake settings.
- `modify_onelake_diagnostics(workspace: Optional[str | UUID] = None, enabled: bool = True, destination_lakehouse: Optional[str | UUID] = None, destination_workspace: Optional[str | UUID] = None)` — Obtains the workspace OneLake settings.
- `modify_immutability_policy(retention_days: int, scope: Literal['DiagnosticLogs'] = 'DiagnosticLogs', workspace: Optional[str | UUID] = None)` — Create or update OneLake immutability settings.

### `_query_scale_out.py`
- `qso_sync(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Triggers a query scale-out sync of read-only replicas for the specified dataset from the specified workspace.
- `qso_sync_status(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[pd.DataFrame, pd.DataFrame]` — Returns the query scale-out sync status for the specified dataset from the specified workspace.
- `disable_qso(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Sets the max read-only replicas to 0, disabling query scale out.
- `set_qso(dataset: str | UUID, auto_sync: bool = True, max_read_only_replicas: int = -1, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Sets the query scale out settings for a semantic model.
- `set_semantic_model_storage_format(dataset: str | UUID, storage_format: str, workspace: Optional[str | UUID] = None)` — Sets the semantic model storage format.
- `list_qso_settings(dataset: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the query scale out settings for a semantic model (or all semantic models within a workspace).
- `set_workspace_default_storage_format(storage_format: str, workspace: Optional[str | UUID] = None)` — Sets the default storage format for semantic models within a workspace.

### `_refresh_semantic_model.py`
- `refresh_semantic_model(dataset: str | UUID, tables: Optional[Union[str, List[str]]] = None, partitions: Optional[Union[str, List[str]]] = None, refresh_type: str = 'full', retry_count: int = 0, apply_refresh_policy: bool = True, max_parallelism: int = 10, workspace: Optional[str | UUID] = None, visualize: bool = False, commit_mode: str = 'transactional') -> pd.DataFrame | None` — Refreshes a semantic model.
- `cancel_dataset_refresh(dataset: str | UUID, request_id: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Cancels the refresh of a semantic model which was executed via the `Enhanced Refresh API <https://learn.microsoft.com/po
- `get_semantic_model_refresh_history(dataset: str | UUID, request_id: Optional[str] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Obtains the semantic model refresh history (refreshes executed via the Enhanced Refresh API).
- `refresh_and_trace_dataset(dataset, workspace, refresh_type, retry_count, apply_refresh_policy, max_parallelism, objects, visualize, commit_mode)`
- `extract_names(partition)`
- `extract_failure_error()`
- `refresh_dataset()`
- `check_refresh_status(request_id)`
- `display_trace_logs(trace, partition_map, widget, title, stop = False)`

### `_semantic_models.py`
- `get_semantic_model_refresh_schedule(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the refresh schedule for the specified dataset from the specified workspace.
- `enable_semantic_model_scheduled_refresh(dataset: str | UUID, workspace: Optional[str | UUID] = None, enable: bool = True)` — Enables the scheduled refresh for the specified dataset from the specified workspace.
- `delete_semantic_model(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a semantic model.
- `update_semantic_model_refresh_schedule(dataset: str | UUID, days: Optional[str | List[str]] = None, times: Optional[str | List[str]] = None, time_zone: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates the refresh schedule for the specified dataset from the specified workspace.
- `list_semantic_model_datasources(dataset: str | UUID, workspace: Optional[str | UUID] = None, expand_details: bool = True) -> pd.DataFrame` — Lists the data sources for the specified semantic model.
- `bind_semantic_model_connection(dataset: str | UUID, connection_id: UUID, connectivity_type: str, connection_type: str, connection_path: str, workspace: Optional[str | UUID] = None)` — Binds a semantic model data source reference to a data connection.
- `unbind_semantic_model_connection(dataset: str | UUID, connection_type: str, connection_path: str, workspace: Optional[str | UUID] = None)` — Unbinds a semantic model data source reference to a data connection.
- `is_valid_time_format(time_str)`

### `_spark.py`
- `list_custom_pools(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists all `custom pools <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>`_ within a works
- `create_custom_pool(pool_name: str, node_size: str, min_node_count: int, max_node_count: int, min_executors: int, max_executors: int, node_family: str = 'MemoryOptimized', auto_scale_enabled: bool = True, dynamic_executor_allocation_enabled: bool = True, workspace: Optional[str | UUID] = None)` — Creates a `custom pool <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>`_ within a worksp
- `update_custom_pool(pool_name: str, node_size: Optional[str] = None, min_node_count: Optional[int] = None, max_node_count: Optional[int] = None, min_executors: Optional[int] = None, max_executors: Optional[int] = None, node_family: Optional[str] = None, auto_scale_enabled: Optional[bool] = None, dynamic_executor_allocation_enabled: Optional[bool] = None, workspace: Optional[str | UUID] = None)` — Updates the properties of a `custom pool <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>
- `delete_custom_pool(pool_name: str, workspace: Optional[str | UUID] = None)` — Deletes a `custom pool <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>`_ within a worksp
- `get_spark_settings(workspace: Optional[str | UUID] = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Shows the spark settings for a workspace.
- `update_spark_settings(automatic_log_enabled: Optional[bool] = None, high_concurrency_enabled: Optional[bool] = None, customize_compute_enabled: Optional[bool] = None, default_pool_name: Optional[str] = None, max_node_count: Optional[int] = None, max_executors: Optional[int] = None, environment_name: Optional[str] = None, runtime_version: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates the spark settings for a workspace.

### `_sql.py`
- `_bytes2mswin_bstr(value: bytes) -> bytes` — Convert a sequence of bytes into a (MS-Windows) BSTR (as bytes).
- `__init__(item: str | UUID, type: Optional[str] = 'Warehouse', workspace: Optional[Union[str, UUID]] = None, timeout: Optional[int] = None)`
- `query(sql: Union[str, List[str]]) -> Union[List[pd.DataFrame], pd.DataFrame, None]` — Runs a SQL or T-SQL query (or multiple queries) against a Fabric Warehouse/Lakehouse.
- `close()`
- `__init__(warehouse: str | UUID, workspace: Optional[Union[str, UUID]] = None, timeout: int = 30)` — Run a SQL or T-SQL query against a Fabric Warehouse.
- `__init__(lakehouse: Optional[str | UUID] = None, workspace: Optional[Union[str, UUID]] = None, timeout: int = 30)` — Run a SQL or T-SQL query against a Fabric lakehouse.
- `__init__(sql_database: str | UUID, workspace: Optional[Union[str, UUID]] = None, timeout: int = 30)` — Run a SQL or T-SQL query against a Fabric SQL database.

### `_sql_audit_settings.py`
- `_get_base_url(item, type, workspace)`
- `get_sql_audit_settings(item: str | UUID, type: Literal['Warehouse', 'SQLEndpoint'], workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the SQL audit settings of a Fabric item.
- `update_sql_audit_settings(item: str | UUID, type: Literal['Warehouse', 'SQLEndpoint'], workspace: Optional[str | UUID] = None, retention_days: Optional[int] = None, state: Optional[str] = None)` — Update settings associated with the item.
- `set_audit_actions_and_group(item: str | UUID, type: Literal['Warehouse', 'SQLEndpoint'], sql_audit_groups: List[str], workspace: Optional[str | UUID] = None)` — Update the audit actions and groups for this item.

### `_sql_endpoints.py`
- `list_sql_endpoints(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the SQL endpoints within a workspace.
- `refresh_sql_endpoint_metadata(item: str | UUID, type: Literal['Lakehouse', 'MirroredDatabase'], workspace: Optional[str | UUID] = None, timeout_unit: Literal['Seconds', 'Minutes', 'Hours', 'Days'] = 'Minutes', timeout_value: int = 15) -> pd.DataFrame` — Refreshes the metadata of a SQL endpoint.

### `_tags.py`
- `list_tags() -> pd.DataFrame` — Shows a list of all the tenant's tags.
- `resolve_tags(tags: str | List[str]) -> List[str]` — Resolves the tags to a list of strings.
- `apply_tags(item: str | UUID, type: str, tags: str | UUID | List[str | UUID], workspace: Optional[str | UUID] = None)` — Shows a list of all the tenant's tags.
- `unapply_tags(item: str | UUID, type: str, tags: str | UUID | List[str | UUID], workspace: Optional[str | UUID] = None)` — Shows a list of all the tenant's tags.

### `_takeover.py`
- `takeover_item_ownership(item: str | UUID, type: Literal['Report', 'SemanticModel'], workspace: Optional[str | UUID] = None)` — Takes over ownership of a Report or Semantic Model.

### `_translations.py`
- `translate_semantic_model(dataset: str | UUID, languages: Union[str, List[str]], exclude_characters: Optional[str] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Translates names, descriptions, display folders for all objects in a semantic model.

### `_user_delegation_key.py`
- `get_user_delegation_key()` — Gets a key that can be used to sign a user delegation SAS (shared access signature). A user delegation SAS grants access

### `_vertipaq.py`
- `vertipaq_analyzer(dataset: str | UUID, workspace: Optional[str | UUID] = None, export: Optional[Literal['table']] = None, read_stats_from_data: bool = False, export_lakehouse: Optional[str | UUID] = None, export_workspace: Optional[str | UUID] = None, export_schema: Optional[str] = None) -> dict[str, pd.DataFrame]` — Displays an HTML visualization of the `Vertipaq Analyzer <https://www.sqlbi.com/tools/vertipaq-analyzer/>`_ statistics f
- `import_vertipaq_analyzer(folder_path: str, file_name: str)` — Imports and visualizes the vertipaq analyzer info from a saved .zip file in your lakehouse.

### `_vpax.py`
- `create_vpax(dataset: str | UUID, workspace: Optional[str | UUID] = None, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None, file_path: Optional[str] = None, read_stats_from_data: bool = False, read_direct_query_stats: bool = False, direct_lake_stats_mode: str = 'ResidentOnly', overwrite: bool = False)` — Creates a .vpax file for a semantic model and saves it to a lakehouse. This is based on `SQL BI's VertiPaq Analyzer <htt
- `_dax_distinctcount(table_name, columns)`

### `_warehouses.py`
- `create_warehouse(warehouse: str, description: Optional[str] = None, case_insensitive_collation: bool = False, workspace: Optional[str | UUID] = None) -> UUID` — Creates a Fabric warehouse.
- `list_warehouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the warehouses within a workspace.
- `delete_warehouse(name: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric warehouse.
- `get_warehouse_tables(warehouse: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the tables in the Fabric warehouse. This function is based on INFORMATION_SCHEMA.TABLES.
- `get_warehouse_columns(warehouse: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the columns in each table within the Fabric warehouse. This function is based on INFORMATION_SCHEMA.COLU

### `_workloads.py`
- `list_workloads(capacity: str | UUID, **kwargs) -> pd.DataFrame` — Returns the current state of the specified capacity workloads.
- `patch_workload(capacity: str | UUID, workload_name: str, state: Optional[str] = None, max_memory_percentage: Optional[int] = None, **kwargs)` — Changes the state of a specific workload to Enabled or Disabled.

### `_workspace_identity.py`
- `provision_workspace_identity(workspace: Optional[str | UUID] = None)` — Provisions a workspace identity for a workspace.
- `deprovision_workspace_identity(workspace: Optional[str | UUID] = None)` — Deprovisions a workspace identity for a workspace.

### `_workspaces.py`
- `delete_user_from_workspace(email_address: str, workspace: Optional[str | UUID] = None)` — Removes a user from a workspace.
- `update_workspace_user(email_address: str, role_name: str, principal_type: Optional[str] = 'User', workspace: Optional[str | UUID] = None)` — Updates a user's role within a workspace.
- `list_workspace_users(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — A list of all the users of a workspace and their roles.
- `add_user_to_workspace(email_address: str, role_name: str, principal_type: Optional[str] = 'User', workspace: Optional[str | UUID] = None)` — Adds a user to a workspace.
- `assign_workspace_to_capacity(capacity: str | UUID, workspace: Optional[str | UUID] = None)` — Assigns a workspace to a capacity.
- `unassign_workspace_from_capacity(workspace: Optional[str | UUID] = None)` — Unassigns a workspace from its assigned capacity.
- `list_workspace_role_assignments(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the members of a given workspace.
- `delete_workspace(workspace: Optional[str | UUID] = None)` — Deletes a workspace.
- `get_workspace_network_communication_policy(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns networking communication policy for the specified workspace. This feature is currently in preview.
- `set_workspace_network_communication_policy(inbound_policy: Literal['Allow', 'Deny'], outbound_policy: Literal['Allow', 'Deny'], workspace: Optional[str | UUID] = None)` — Sets networking communication policy for the specified workspace. This API uses the PUT method and will overwrite all se
- `get_workspace_git_outbound_policy(workspace: Optional[str | UUID] = None) -> str` — Returns Git Outbound policy for the specified workspace.
- `set_workspace_git_outbound_policy(policy: Literal['Allow', 'Deny'], workspace: Optional[str | UUID] = None)` — Sets Git Outbound policy for the specified workspace, when Outbound policy is set to 'Deny'.

### `admin/_activities.py`
- `list_activity_events(start_time: str, end_time: str, activity_filter: Optional[str] = None, user_id_filter: Optional[str] = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Shows a list of audit activity events for a tenant.

### `admin/_apps.py`
- `list_apps(top: Optional[int] = 1000, skip: Optional[int] = None) -> pd.DataFrame` — Shows a list of apps in the organization.
- `_resolve_app_id(app: str | UUID) -> str`
- `list_app_users(app: str | UUID) -> pd.DataFrame` — Shows a list of users that have access to the specified app.

### `admin/_artifacts.py`
- `list_unused_artifacts(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of datasets, reports, and dashboards that have not been used within 30 days for the specified workspace.

### `admin/_basic_functions.py`
- `list_workspaces(capacity: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, workspace_state: Optional[str] = None, workspace_type: Optional[str] = None, **kwargs) -> pd.DataFrame` — Lists workspaces for the organization. This function is the admin version of list_workspaces.
- `assign_workspaces_to_capacity(source_capacity: Optional[str | UUID] = None, target_capacity: Optional[str | UUID] = None, workspace: Optional[str | UUID] | List[str | UUID] = None)` — Assigns a workspace to a capacity. This function is the admin version.
- `unassign_workspaces_from_capacity(workspaces: str | List[str] | UUID | List[UUID])` — Unassigns workspace(s) from their capacity.
- `list_modified_workspaces(modified_since: Optional[str] = None, exclude_inactive_workspaces: Optional[bool] = False, exclude_personal_workspaces: Optional[bool] = False) -> pd.DataFrame` — Gets a list of workspace IDs in the organization.
- `list_workspace_access_details(workspace: Optional[Union[str, UUID]] = None) -> pd.DataFrame` — Shows a list of users (including groups and Service Principals) that have access to the specified workspace.
- `_resolve_workspace_name(workspace_id: Optional[UUID] = None) -> str`
- `_resolve_workspace_name_and_id(workspace: str | UUID) -> Tuple[str, UUID]`
- `list_workspace_users(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of users that have access to the specified workspace.

### `admin/_capacities.py`
- `patch_capacity(capacity: str | UUID, tenant_key_id: UUID)` — Changes specific capacity information. Currently, this API call only supports changing the capacity's encryption key.
- `_resolve_capacity_name_and_id(capacity: str | UUID) -> Tuple[str, UUID]`
- `_resolve_capacity_id(capacity: str | UUID) -> UUID`
- `_list_capacities_meta() -> pd.DataFrame` — Shows the a list of capacities and their properties. This function is the admin version.
- `get_capacity_assignment_status(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the status of the assignment-to-capacity operation for the specified workspace.
- `get_capacity_state(capacity: Optional[str | UUID] = None)` — Gets the state of a capacity.
- `list_capacities(capacity: Optional[str | UUID] = None, include_tenant_key: bool = False) -> pd.DataFrame` — Shows the a list of capacities and their properties.
- `list_capacity_users(capacity: str | UUID) -> pd.DataFrame` — Shows a list of users that have access to the specified workspace.
- `get_refreshables(top: Optional[int] = None, expand: Optional[str] = None, filter: Optional[str] = None, skip: Optional[int] = None, capacity: Optional[str | UUID] = None) -> pd.DataFrame | dict` — Returns a list of refreshables for the organization within a capacity.

### `admin/_dataflows.py`
- `export_dataflow(dataflow: str | UUID, workspace: Optional[str | UUID] = None) -> dict` — Shows a list of datasets for the organization.

### `admin/_datasets.py`
- `list_datasets(top: Optional[int] = None, filter: Optional[str] = None, skip: Optional[int] = None) -> pd.DataFrame` — Shows a list of datasets for the organization.
- `_resolve_dataset_id(dataset: str | UUID) -> str`
- `list_dataset_users(dataset: str | UUID) -> pd.DataFrame` — Shows a list of users that have access to the specified dataset.

### `admin/_domains.py`
- `resolve_domain_id(domain: Optional[str | UUID] = None, **kwargs) -> UUID` — Obtains the domain Id for a given domain name.
- `resolve_domain_name(domain: Optional[str | UUID], **kwargs) -> UUID` — Obtains the domain name for a given domain ID.
- `list_domains(non_empty_only: bool = False) -> pd.DataFrame` — Shows a list of domains.
- `list_domain_workspaces(domain: Optional[str] = None, **kwargs) -> pd.DataFrame` — Shows a list of workspaces within the domain.
- `create_domain(domain_name: str, description: Optional[str] = None, parent_domain: Optional[str | UUID] = None, **kwargs)` — Creates a new domain.
- `delete_domain(domain: Optional[str | UUID], **kwargs)` — Deletes a domain.
- `update_domain(domain: Optional[str | UUID] = None, description: Optional[str] = None, contributors_scope: Optional[str] = None, **kwargs)` — Updates a domain's properties.
- `assign_domain_workspaces_by_capacities(domain: str | UUID, capacity_names: str | List[str], **kwargs)` — Assigns all workspaces that reside on the specified capacities to the specified domain.
- `assign_domain_workspaces(domain: str | UUID, workspace: str | UUID | List[str | UUID], **kwargs)` — Assigns workspaces to the specified domain by workspace.
- `unassign_all_domain_workspaces(domain: str | UUID)` — Unassigns all workspaces from the specified domain.
- `unassign_domain_workspaces(domain: str | UUID, workspace_names: str | List[str])` — Unassigns workspaces from the specified domain by workspace.
- `sync_role_assignments_to_subdomains(domain: str | UUID, role: Literal['Admin', 'Contributor'])` — Sync the role assignments from the specified domain to its subdomains.

### `admin/_external_data_share.py`
- `list_external_data_shares() -> pd.DataFrame` — Lists external data shares in the tenant. This function is for admins.
- `revoke_external_data_share(external_data_share_id: UUID, item_id: UUID, workspace: str | UUID)` — Revokes the specified external data share. Note: This action cannot be undone.

### `admin/_git.py`
- `list_git_connections() -> pd.DataFrame` — Shows a list of Git connections.

### `admin/_items.py`
- `_resolve_item_id(item: str, type: Optional[str] = None, workspace: Optional[str | UUID] = None) -> UUID`
- `_resolve_item_name_and_id(item: str, type: Optional[str] = None, workspace: Optional[str | UUID] = None, **kwargs) -> Tuple[str, UUID]`
- `list_items(capacity: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, state: Optional[str] = None, type: Optional[str] = None, item: Optional[str | UUID] = None, **kwargs) -> pd.DataFrame` — Shows a list of active Fabric and Power BI items.
- `list_item_access_details(item: str | UUID, type: str, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of users (including groups and service principals) and lists their workspace roles.

### `admin/_labels.py`
- `bulk_set_labels(items: List[dict], label_id: UUID, assignment_method: Literal['Standard', 'Priviledged'] = 'Standard')` — Sets sensitivity labels on Fabric items.
- `bulk_remove_labels(items: List[dict])` — Removes sensitivity labels from Fabric items.

### `admin/_reports.py`
- `list_reports(top: Optional[int] = None, skip: Optional[int] = None, filter: Optional[str] = None) -> pd.DataFrame` — Shows a list of reports for the organization.
- `_resolve_report_id(report: str | UUID) -> str`
- `list_report_users(report: str | UUID) -> pd.DataFrame` — Shows a list of users that have access to the specified report.
- `list_report_subscriptions(report: str | UUID) -> pd.DataFrame` — Shows a list of report subscriptions along with subscriber details. This is a preview API call.

### `admin/_scanner.py`
- `scan_workspaces(data_source_details: bool = False, dataset_schema: bool = False, dataset_expressions: bool = False, lineage: bool = False, artifact_users: bool = False, workspace: Optional[str | UUID] | List[str | UUID] = None) -> dict` — Gets the scan result for the specified scan.

### `admin/_shared.py`
- `list_widely_shared_artifacts(api_name: str = 'LinksSharedToWholeOrganization') -> pd.DataFrame` — Returns a list of Power BI reports that are shared with the whole organization through links or a list of Power BI items

### `admin/_sharing_links.py`
- `remove_all_sharing_links(sharing_link_type: str = 'OrgLink')` — Deletes all organization sharing links for all Fabric items in the tenant. This action cannot be undone.
- `remove_sharing_links(items: List[dict], sharing_link_type: str = 'OrgLink')` — Deletes all organization sharing links for the specified Fabric items. This action cannot be undone.

### `admin/_tags.py`
- `resolve_tag_id(tag: str | UUID)`
- `create_tags(tags: str | List[str])` — Creates a new tag or tags.
- `delete_tag(tag: str | UUID)` — Deletes a tag.
- `update_tag(name: str, tag: str | UUID)` — Updates the name of a tag.

### `admin/_tenant.py`
- `list_tenant_settings() -> pd.DataFrame` — Lists all tenant settings.
- `list_capacity_tenant_settings_overrides(capacity: Optional[str | UUID] = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Returns list of tenant setting overrides that override at the capacities.
- `list_capacities_delegated_tenant_settings(return_dataframe: bool = True) -> pd.DataFrame | dict` — Returns list of tenant setting overrides that override at the capacities.
- `delete_capacity_tenant_setting_override(capacity: str | UUID, tenant_setting: str)` — Remove given tenant setting override for given capacity Id.
- `delete_all_capacity_tenant_setting_overrides(capacity: Optional[str | UUID] = None, tenant_setting: Optional[str] = None, dry_run: bool = True) -> pd.DataFrame` — Deletes and returns list of tenant setting overrides that override at the capacities after applying the tenant_setting f
- `update_tenant_setting(tenant_setting: str, enabled: bool, delegate_to_capacity: Optional[bool] = None, delegate_to_domain: Optional[bool] = None, delegate_to_workspace: Optional[bool] = None, enabled_security_groups: Optional[List[dict]] = None, excluded_security_groups: Optional[List[dict]] = None, properties: Optional[List[dict]] = None)` — Update a given tenant setting.
- `update_capacity_tenant_setting_override(capacity: str | UUID, tenant_setting: str, enabled: bool, delegate_to_workspace: Optional[bool] = None, enabled_security_groups: Optional[List[dict]] = None, excluded_security_groups: Optional[List[dict]] = None)` — Update given tenant setting override for given capacity.
- `list_workspaces_tenant_settings_overrides() -> pd.DataFrame` — Shows a list of workspace delegation setting overrides. In order to run this function, you must enable the workspace's d
- `list_domain_tenant_settings_overrides() -> pd.DataFrame` — Shows a list of domain delegation setting overrides.
- `enable_item_recovery(enabled: bool, retention_days: Optional[int] = 7)` — Enables or disables item recovery in the tenant.
- `create_new_data(setting, capacity_id = None)`
- `process_responses(responses, capacity_id = None, return_dataframe = False)`

### `admin/_tenant_keys.py`
- `list_tenant_keys() -> pd.DataFrame` — Returns the encryption keys for the tenant.
- `rotate_tenant_key(tenant_key_id: UUID, key_vault_key_identifier: str)` — Rotate the encryption key for Power BI workspaces assigned to a capacity.

### `admin/_users.py`
- `list_access_entities(user_email_address: str) -> pd.DataFrame` — Shows a list of permission details for Fabric and Power BI items the specified user can access.
- `list_user_subscriptions(user: str | UUID) -> pd.DataFrame` — Shows a list of subscriptions for the specified user. This is a preview API call.

### `admin/_workspaces.py`
- `add_user_to_workspace(user: str | UUID, role: str = 'Member', principal_type: str = 'User', workspace: Optional[str | UUID] = None)` — Grants user permissions to the specified workspace.
- `delete_user_from_workspace(user: str | UUID, workspace: Optional[str | UUID] = None, is_group: Optional[bool] = None, profile_id: Optional[str] = None)` — Removes user permissions from the specified workspace.
- `restore_deleted_workspace(workspace_id: UUID, name: str, email_address: str)` — Restores a deleted workspace.
- `list_orphaned_workspaces(top: int = 100) -> pd.DataFrame` — Shows a list of orphaned workspaces (those with no users or no admins).

### `apache_airflow_job/_files.py`
- `list_apache_airflow_job_files(apache_airflow_job: str | UUID, workspace: Optional[str | UUID] = None, root_path: Optional[str] = None) -> pd.DataFrame` — Shows a list of Apache Airflow job files from the specified Apache Airflow job.
- `delete_apache_airflow_job_file(apache_airflow_job: str | UUID, file_path: str, workspace: Optional[str | UUID] = None)` — Deletes a file from a Fabric Apache Airflow Job.
- `create_or_update_apache_airflow_job_file(apache_airflow_job: str | UUID, file_path: str, file_content: bytes, workspace: Optional[str | UUID] = None)` — Creates or updates an Apache Airflow job file.

### `apache_airflow_job/_items.py`
- `list_apache_airflow_jobs(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the Apache Airflow Jobs within a workspace.
- `delete_apache_airflow_job(apache_airflow_job: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric Apache Airflow Job.

### `connection/_items.py`
- `delete_connection(connection: str | UUID)` — Delete a connection.
- `delete_connection_role_assignment(connection: str | UUID, role_assignment_id: UUID)` — Delete the specified role assignment for the connection.
- `resolve_connection_id(connection: str | UUID) -> UUID`
- `list_connection_role_assignments(connection: str | UUID) -> pd.DataFrame` — Returns a list of connection role assignments.
- `list_connections() -> pd.DataFrame` — Lists all available connections.
- `list_item_connections(item: Optional[str | UUID] = None, type: Optional[str] = None, workspace: Optional[str | UUID] = None, **kwargs) -> pd.DataFrame` — Shows the list of connections that the specified item is connected to.
- `list_supported_connection_types(gateway: Optional[str | UUID] = None, show_all_creation_methods: bool = False) -> pd.DataFrame`
- `create_cloud_connection(name: str, server_name: str, database_name: str, user_name: str, password: str, privacy_level: str, connection_encryption: Literal['Encrypted', 'Any', 'NotEncrypted'] = 'NotEncrypted', skip_test_connection: bool = False)` — Creates a shared cloud connection.
- `create_on_prem_connection(name: str, gateway: str | UUID, server_name: str, database_name: str, credentials: str, privacy_level: str, connection_encryption: Literal['Encrypted', 'Any', 'NotEncrypted'] = 'NotEncrypted', skip_test_connection: bool = False)` — Creates an on-premises connection.
- `create_vnet_connection(name: str, gateway: str | UUID, server_name: str, database_name: str, user_name: str, password: str, privacy_level: str, connection_encryption: Literal['Encrypted', 'Any', 'NotEncrypted'] = 'NotEncrypted', skip_test_connection: bool = False)` — Creates a virtual network gateway connection.

### `data_pipeline/_items.py`
- `list_data_pipelines(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the data pipelines within a workspace.
- `create_data_pipeline(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric data pipeline.
- `delete_data_pipeline(name: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric data pipeline.
- `get_data_pipeline_definition(name: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True) -> dict | pd.DataFrame` — Obtains the definition of a data pipeline.

### `dataflow/_items.py`
- `list_dataflows(workspace: Optional[str | UUID] = None)` — Shows a list of all dataflows which exist within a workspace.
- `assign_workspace_to_dataflow_storage(dataflow_storage_account: str, workspace: Optional[str | UUID] = None)` — Assigns a dataflow storage account to a workspace.
- `list_dataflow_storage_accounts() -> pd.DataFrame` — Shows the accessible dataflow storage accounts.
- `list_upstream_dataflows(dataflow: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of upstream dataflows for the specified dataflow.
- `resolve_dataflow_name_and_id_and_generation(dataflow: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[str, UUID, str]`
- `get_dataflow_definition(dataflow: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True) -> dict` — Obtains the definition of a dataflow. This supports Gen1, Gen2 and Gen 2 CI/CD dataflows.
- `upgrade_dataflow(dataflow: str | UUID, workspace: Optional[str | UUID] = None, new_dataflow_name: Optional[str] = None, new_dataflow_workspace: Optional[str | UUID] = None)` — Creates a Dataflow Gen2 CI/CD item based on the mashup definition from an existing Gen1/Gen2 dataflow. After running thi
- `create_dataflow(name: str, workspace: Optional[str | UUID] = None, description: Optional[str] = None, definition: Optional[dict] = None)` — Creates a native Fabric Dataflow Gen2 CI/CD item.
- `discover_dataflow_parameters(dataflow: str | UUID, workspace: str | UUID) -> pd.DataFrame` — Retrieves all parameters defined in the specified Dataflow.
- `collect_upstreams(dataflow_id, dataflow_name, workspace_id, workspace_name)`

### `dataflow/_query_execution.py`
- `execute_query(dataflow: str | UUID, query_name: str, custom_mashup_document: Optional[str] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Executes a query against a dataflow and returns the result.

### `daxlib/_functions.py`
- `get_daxlib_package_and_version(package_name: str, version: str = None) -> Tuple[str, str]`
- `get_package_tmdl(package_name: str, version: str = None) -> str` — Gets the TMDL of a `DAXLib.org <https://www.daxlib.org>`_ package.
- `extract_functions_list(text: str) -> List[Dict[str, str]]`
- `get_package_functions(package_name: str, version: str = None) -> List[Dict[str, str]]` — Gets the list of functions from a `DAXLib.org <https://www.daxlib.org>`_ package.
- `add_remove_update_package_to_semantic_model(dataset: str | UUID, package_name: str, version: str = None, workspace: Optional[str | UUID] = None, method: Literal['add', 'remove', 'update'] = 'add')`
- `add_package_to_semantic_model(dataset: str | UUID, package_name: str, version: str = None, workspace: Optional[str | UUID] = None)` — Adds functions from a `DAXLib.org <https://www.daxlib.org>`_ package to a semantic model (if the package is not already 
- `remove_package_from_semantic_model(dataset: str | UUID, package_name: str, version: str = None, workspace: Optional[str | UUID] = None)` — Removes functions from a `DAXLib.org <https://www.daxlib.org>`_ package from a semantic model.
- `update_package_in_semantic_model(dataset: str | UUID, package_name: str, version: str = None, workspace: Optional[str | UUID] = None)` — Updates functions from a `DAXLib.org <https://www.daxlib.org>`_ package in a semantic model to a specific version of the
- `package_exists(tom, package_name: str) -> bool`

### `deployment_pipeline/_items.py`
- `resolve_deployment_pipeline_id(deployment_pipeline: str | UUID) -> UUID` — Obtains the Id for a given deployment pipeline.
- `resolve_stage_id(deployment_pipeline_id: UUID, stage: str | UUID)`
- `list_deployment_pipelines() -> pd.DataFrame` — Shows a list of deployment pipelines the user can access.
- `list_deployment_pipeline_stages(deployment_pipeline: str | UUID) -> pd.DataFrame` — Shows the specified deployment pipeline stages.
- `list_deployment_pipeline_stage_items(deployment_pipeline: str | UUID, stage: str | UUID) -> pd.DataFrame` — Shows the supported items from the workspace assigned to the specified stage of the specified deployment pipeline.
- `list_deployment_pipeline_role_assignments(deployment_pipeline: str | UUID) -> pd.DataFrame` — Shows the role assignments for the specified deployment pipeline.
- `delete_deployment_pipeline(deployment_pipeline: str | UUID)` — Deletes the specified deployment pipeline.
- `list_deployment_pipeline_operations(deployment_pipeline: str | UUID) -> pd.DataFrame` — Shows the operations for the specified deployment pipeline.
- `unassign_workspace_from_stage(deployment_pipeline: str | UUID, stage: str | UUID)` — Unassigns the workspace from the specified stage of the specified deployment pipeline.
- `assign_workspace_to_stage(deployment_pipeline: str | UUID, stage: str | UUID, workspace: Optional[str | UUID] = None)` — Unassigns the workspace from the specified stage of the specified deployment pipeline.
- `deploy_stage_content(deployment_pipeline: str | UUID, source_stage_id: UUID, target_stage_id: UUID, items: Optional[dict | List[dict]] = None, note: Optional[str] = None, allow_cross_region_deployment: Optional[bool] = False, capacity: Optional[str | UUID] = None, workspace_name: Optional[str] = None)` — Deploys items from the specified stage of the specified deployment pipeline.

### `directlake/_autosync.py`
- `set_autosync(dataset: str | UUID, workspace: Optional[str | UUID] = None, enable: bool = True)` — Enables or disables AutoSync for a Direct Lake semantic model.

### `directlake/_directlake_schema_compare.py`
- `direct_lake_schema_compare(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Checks that all the tables in a Direct Lake semantic model map to tables in their corresponding lakehouse and that the c

### `directlake/_directlake_schema_sync.py`
- `direct_lake_schema_sync(dataset: str | UUID, workspace: Optional[str | UUID] = None, add_to_model: bool = False, remove_from_model: bool = False) -> pd.DataFrame` — Shows/adds columns which exist in the lakehouse but do not exist in the semantic model (only for tables in the semantic 

### `directlake/_dl_helper.py`
- `check_fallback_reason(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the reason a table in a Direct Lake semantic model would fallback to DirectQuery.
- `generate_direct_lake_semantic_model(dataset: str, lakehouse_tables: Union[str, List[str]], workspace: Optional[str | UUID] = None, lakehouse: Optional[str] = None, lakehouse_workspace: Optional[str | UUID] = None, schema: Optional[str] = None, overwrite: bool = False, refresh: bool = True)` — Dynamically generates a Direct Lake semantic model based on tables in a Fabric lakehouse.
- `get_direct_lake_source(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[str, str, UUID, UUID]` — Obtains the source information for a direct lake semantic model (if the source is located in the same workspace as the s
- `dyn_connect()`

### `directlake/_generate_shared_expression.py`
- `generate_shared_expression(item_name: Optional[str] = None, item_type: str = 'Lakehouse', workspace: Optional[str | UUID] = None, use_sql_endpoint: bool = True) -> str` — Dynamically generates the M expression used by a Direct Lake model for a given lakehouse/warehouse.

### `directlake/_get_shared_expression.py`
- `get_shared_expression(lakehouse: Optional[str] = None, workspace: Optional[str | UUID] = None) -> str` — Dynamically generates the M expression used by a Direct Lake model for a given lakehouse.

### `directlake/_guardrails.py`
- `get_direct_lake_guardrails() -> pd.DataFrame` — Shows the guardrails for when Direct Lake semantic models will fallback to Direct Query
- `get_sku_size(workspace: Optional[str | UUID] = None) -> str` — Shows the SKU size for a workspace.
- `get_directlake_guardrails_for_sku(sku_size: str) -> pd.DataFrame` — Shows the guardrails for Direct Lake based on the SKU used by your workspace's capacity.

### `directlake/_list_directlake_model_calc_tables.py`
- `list_direct_lake_model_calc_tables(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the calculated tables and their respective DAX expression for a Direct Lake model (which has been migrated from im

### `directlake/_show_unsupported_directlake_objects.py`
- `show_unsupported_direct_lake_objects(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> Tuple[pd.DataFrame, pd.DataFrame, pd.DataFrame]` — Returns a list of a semantic model's objects which are not supported by Direct Lake based on

### `directlake/_sources.py`
- `_extract_expression_list(expression)` — Finds the pattern for DL/SQL & DL/OL expressions in the semantic model.
- `_get_direct_lake_expressions(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> dict` — Extracts a dictionary of all Direct Lake expressions from a semantic model.
- `get_direct_lake_sources(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> List[dict]` — Retrieves a list of the Direct Lake sources used in a semantic model, including their type, workspace, and whether they 

### `directlake/_update_directlake_model_lakehouse_connection.py`
- `update_direct_lake_model_lakehouse_connection(dataset: str | UUID, workspace: Optional[str | UUID] = None, lakehouse: Optional[str] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Remaps a Direct Lake semantic model's SQL Endpoint connection to a new lakehouse.
- `update_direct_lake_model_connection(dataset: str | UUID, workspace: Optional[str | UUID] = None, source: Optional[str | UUID] = None, source_type: Literal['Lakehouse', 'Warehouse'] = 'Lakehouse', source_workspace: Optional[str | UUID] = None, use_sql_endpoint: bool = True, tables: Optional[str | List[str]] = None)` — Remaps a Direct Lake semantic model's SQL Endpoint connection to a new lakehouse/warehouse.
- `generate_unique_name(existing_names)`

### `directlake/_update_directlake_partition_entity.py`
- `update_direct_lake_partition_entity(dataset: str | UUID, table_name: Union[str, List[str]], entity_name: Union[str, List[str]], schema: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Remaps a table (or tables) in a Direct Lake semantic model to a table in a lakehouse.
- `add_table_to_direct_lake_semantic_model(dataset: str | UUID, table_name: str, lakehouse_table_name: str, refresh: bool = True, workspace: Optional[str | UUID] = None, columns: Optional[List[str] | str] = None)` — Adds a table and all of its columns to a Direct Lake semantic model, based on a Fabric lakehouse table.

### `directlake/_warm_cache.py`
- `warm_direct_lake_cache_perspective(dataset: str | UUID, perspective: str, add_dependencies: bool = False, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Warms the cache of a Direct Lake semantic model by running a simple DAX query against the columns in a perspective.
- `warm_direct_lake_cache_isresident(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Performs a refresh on the semantic model and puts the columns which were in memory prior to the refresh back into memory
- `_put_columns_into_memory(dataset, workspace, col_df, return_dataframe: bool = True)`

### `environment/_items.py`
- `create_environment(environment: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric environment.
- `list_environments(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the environments within a workspace.
- `delete_environment(environment: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric environment.
- `publish_environment(environment: str | UUID, workspace: Optional[str | UUID] = None)` — Publishes a Fabric environment.
- `cancel_publish_environment(environment: str | UUID, workspace: Optional[str | UUID] = None)` — Trigger an environment publish cancellation.

### `environment/_pubstage.py`
- `_get_spark_compute(environment: str | UUID, workspace: Optional[str | UUID] = None, staging: bool = False) -> pd.DataFrame`
- `get_published_spark_compute(environment: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the Spark compute of a published Fabric environment.
- `get_staging_spark_compute(environment: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the Spark compute of a staging Fabric environment.
- `_list_libraries(environment: str | UUID, workspace: Optional[str | UUID] = None, staging: bool = False) -> pd.DataFrame`
- `list_published_libraries(environment: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the published libraries of a Fabric environment.
- `list_staging_libraries(environment: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the staging libraries of a Fabric environment.

### `event_schema_set/_items.py`
- `list_event_schema_sets(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of Event Schema Sets from the specified workspace.
- `delete_event_schema_set(event_schema_set: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes an Event Schema Set from the specified workspace.

### `eventhouse/_items.py`
- `create_eventhouse(name: str, definition: Optional[dict], description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric eventhouse.
- `list_eventhouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the eventhouses within a workspace.
- `delete_eventhouse(name: str, workspace: Optional[str | UUID] = None)` — Deletes a Fabric eventhouse.
- `get_eventhouse_definition(eventhouse: str | UUID, workspace: Optional[str | UUID] = None, return_dataframe: bool = False) -> dict | pd.DataFrame` — Gets the eventhouse definition.

### `eventstream/_items.py`
- `list_eventstreams(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the eventstreams within a workspace.
- `create_eventstream(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric eventstream.
- `delete_eventstream(eventstream: str | UUID, workspace: Optional[str | UUID] = None, **kwargs)` — Deletes a Fabric eventstream.
- `get_eventstream_definition(eventstream: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True, return_dataframe: bool = False) -> dict`
- `list_eventstream_destinations(eventstream: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists the destinations of the specified eventstream.
- `list_eventstream_sources(eventstream: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists the destinations of the specified eventstream.

### `eventstream/_topology.py`
- `get_eventstream_destination(eventstream: str | UUID, destination_id: UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the specified destination of the eventstream.
- `get_eventstream_destination_connection(eventstream: str | UUID, destination_id: UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the connection information of a specified destination of the eventstream. Only custom endpoints destinations are
- `get_eventstream_source(eventstream: str | UUID, source_id: UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the specified source of the eventstream.
- `get_eventstream_source_connection(eventstream: str | UUID, source_id: UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the connection information of specified source of the eventstream. Only custom endpoints sources are supported.
- `get_eventstream_topology(eventstream: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the topology of the specified eventstream.
- `resume_eventstream(eventstream: str | UUID, workspace: Optional[str | UUID] = None)` — Resume running all supported sources and destinations of the eventstream.
- `resume_eventstream_destination(eventstream: str | UUID, destination_id: UUID, workspace: Optional[str | UUID] = None)` — Resume running the specified destination in the eventstream.
- `resume_eventstream_source(eventstream: str | UUID, source_id: UUID, workspace: Optional[str | UUID] = None)` — Resume running the specified source in the eventstream.
- `pause_eventstream(eventstream: str | UUID, workspace: Optional[str | UUID] = None) -> dict` — Pause running all supported sources and destinations of the eventstream.
- `pause_eventstream_destination(eventstream: str | UUID, destination_id: UUID, workspace: Optional[str | UUID] = None)` — Pause running the specified destination in the eventstream.
- `pause_eventstream_source(eventstream: str | UUID, source_id: UUID, workspace: Optional[str | UUID] = None)` — Pause running the specified source in the eventstream.

### `external_data_share/_items.py`
- `create_external_data_share(item_name: str, item_type: str, paths: str | List[str], recipient: str, workspace: Optional[str | UUID] = None)` — Creates an external data share for a given path or list of paths in the specified item.
- `revoke_external_data_share(external_data_share_id: UUID, item_name: str, item_type: str, workspace: Optional[str | UUID] = None)` — Revokes the specified external data share. Note: This action cannot be undone.
- `list_external_data_shares_in_item(item_name: str, item_type: str, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of the external data shares that exist for the specified item.
- `delete_external_data_share(external_data_share_id: UUID, item: str | UUID, item_type: str, workspace: Optional[str | UUID] = None)` — Deletes the specified external data share.

### `gateway/_items.py`
- `list_gateways() -> pd.DataFrame` — Returns a list of all gateways the user has permission for, including on-premises, on-premises (personal mode), and virt
- `resolve_gateway_id(gateway: str | UUID) -> UUID`
- `delete_gateway(gateway: str | UUID)` — Deletes a gateway.
- `list_gateway_role_assigments(gateway: str | UUID) -> pd.DataFrame` — Returns a list of gateway role assignments.
- `delete_gateway_role_assignment(gateway: str | UUID, role_assignment_id: UUID)` — Delete the specified role assignment for the gateway.
- `resolve_gateway_member_id(gateway: str | UUID, gateway_member: str | UUID) -> UUID`
- `delete_gateway_member(gateway: str | UUID, gateway_member: str | UUID)` — Delete gateway member of an on-premises gateway.
- `list_gateway_members(gateway: str | UUID) -> pd.DataFrame` — Lists gateway members of an on-premises gateway.
- `create_vnet_gateway(name: str, capacity: str | UUID, inactivity_minutes_before_sleep: int, number_of_member_gateways: int, subscription_id: str, resource_group: str, virtual_network: str, subnet: str)` — Creates a virtual network gateway.
- `update_on_premises_gateway(gateway: str | UUID, allow_cloud_connection_refresh: Optional[bool] = None, allow_custom_connectors: Optional[bool] = None, load_balancing_setting: Optional[str] = None)` — Updates an on-premises gateway.
- `update_vnet_gateway(gateway: str | UUID, capacity: str | UUID, inactivity_minutes_before_sleep: Optional[int] = None, number_of_member_gateways: Optional[int] = None)` — Updates a virtual network gateway.
- `bind_semantic_model_to_gateway(dataset: str | UUID, gateway: str | UUID, workspace: Optional[str | UUID] = None, data_source_object_ids: Optional[List[UUID]] = None)` — Binds the specified dataset from the specified workspace to the specified gateway.

### `git/_items.py`
- `connect_workspace_to_azure_dev_ops(organization_name: str, project_name: str, repository_name: str, branch_name: str, directory_name: str, workspace: Optional[str | UUID] = None)` — Connects a workspace to an Azure DevOps git repository.
- `connect_workspace_to_github(owner_name: str, repository_name: str, branch_name: str, directory_name: str, connection_id: UUID, source: Literal['ConfiguredConnection', 'Automatic', 'None'] = 'ConfiguredConnection', workspace: Optional[str | UUID] = None)` — Connects a workspace to a GitHub git repository.
- `disconnect_workspace_from_git(workspace: Optional[str | UUID] = None)` — Disconnects a workspace from a git repository.
- `get_status(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Obtains the Git status of items in the workspace, that can be committed to Git.
- `get_connection(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Obtains the Git status of items in the workspace, that can be committed to Git.
- `initialize_connection(workspace: Optional[str | UUID] = None) -> str` — Initializes a connection for a workspace that is connected to Git.
- `commit_to_git(comment: str, item_ids: UUID | List[UUID] = None, workspace: Optional[str | UUID] = None)` — Commits all or a selection of items within a workspace to Git.
- `update_from_git(remote_commit_hash: str, conflict_resolution_policy: str, workspace_head: Optional[str] = None, allow_override: bool = False, workspace: Optional[str | UUID] = None)` — Updates the workspace with commits pushed to the connected branch.
- `get_my_git_credentials(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the user's Git credentials configuration details.
- `update_my_git_credentials(source: str, connection_id: Optional[UUID] = None, workspace: Optional[str | UUID] = None)` — Updates the user's Git credentials configuration details.

### `graph/_groups.py`
- `resolve_group_id(group: str | UUID) -> UUID` — Resolves the group ID from the group name or ID.
- `list_groups() -> pd.DataFrame` — Shows a list of groups and their properties.
- `_get_group(group_id: UUID) -> pd.DataFrame` — Shows a list of groups and their properties.
- `list_group_members(group: str | UUID) -> pd.DataFrame` — Shows a list of the members of a group.
- `list_group_transitive_members(group: str | UUID) -> pd.DataFrame` — Shows a list of the members of a group. This operation is transitive and returns a flat list of all nested members.
- `list_group_owners(group: str | UUID) -> pd.DataFrame` — Shows a list of the owners of a group.
- `_base_add_to_group(group: str | UUID, object: str | UUID, object_type: Literal['members', 'owners'])`
- `add_group_members(group: str | UUID, user: str | UUID | List[str | UUID])` — Adds a member to a group.
- `add_group_owners(group: str | UUID, user: str | UUID | List[str | UUID])` — Adds an owner to a group.
- `renew_group(group: str | UUID)` — Renews the group.
- `create_group(display_name: str, description: Optional[str] = None, mail_enabled: bool = False, security_enabled: bool = True, mail_nickname: str = None, owners: Optional[str | UUID | List[str | UUID]] = None, members: Optional[str | UUID | List[str | UUID]] = None)` — Creates a new group.
- `delete_group(group: str | UUID)` — Deletes a group.
- `update_group(group: str | UUID, display_name: Optional[str] = None, mail_nickname: Optional[str] = None, description: Optional[str] = None, security_enabled: Optional[bool] = None)` — Updates a group's properties.

### `graph/_sensitivity_labels.py`
- `list_sensitivity_labels(user: Optional[str | UUID] = None) -> pd.DataFrame` — Get a list of `sensitivity label <https://learn.microsoft.com/graph/api/resources/security-sensitivitylabel>`_ objects a
- `resolve_sensitivity_label_id(label: str | UUID, user: Optional[str | UUID] = None) -> UUID | None` — Resolve a sensitivity label name or ID to its corresponding sensitivity label ID.

### `graph/_teams.py`
- `list_teams() -> pd.DataFrame` — Shows a list of teams and their properties.
- `list_chats(user: str | UUID) -> pd.DataFrame` — In progress...
- `send_teams_message(chat_id: str, message: str)` — In progress...

### `graph/_user_licenses.py`
- `add_user_license(user: str | UUID, sku_id: UUID, disabled_plans: Optional[UUID | List[UUID]] = None)` — Assigns a license to a user.
- `remove_user_license(user: str | UUID, sku_ids: UUID | List[UUID])` — Removes a license from a user.

### `graph/_users.py`
- `resolve_user_id(user: str | UUID) -> UUID` — Resolves the user ID from the user principal name or ID.
- `get_user(user: str | UUID, show_manager: bool = False) -> pd.DataFrame` — Shows properties of a given user.
- `list_users(show_manager: bool = False) -> pd.DataFrame` — Shows a list of users and their properties.
- `send_mail(user: UUID | str, subject: str, to_recipients: str | List[str], content: str, content_type: Literal['Text', 'HTML'] = 'Text', cc_recipients: Optional[str | List[str]] = None, bcc_recipients: Optional[str | List[str]] = None, priority: Literal['Normal', 'High', 'Low'] = 'Normal', attachments: Optional[str | List[str]] = None)` — Sends an email to the specified recipients.
- `create_user(display_name: str, user_principal_name: str, mail_nickname: str, password: str, account_enabled: bool = True, force_change_password_next_sign_in: bool = True)` — Creates a new user.
- `delete_user(user: str | UUID)` — Deletes a user.
- `update_user(user: str | UUID, display_name: Optional[str] = None, user_principal_name: Optional[str] = None, given_name: Optional[str] = None, surname: Optional[str] = None, job_title: Optional[str] = None, mail_nickname: Optional[str] = None, my_site: Optional[str] = None, office_location: Optional[str] = None, account_enabled: Optional[bool] = None)` — Updates a user's properties.
- `file_path_to_content_bytes(file_path)`

### `graph_model/_background_jobs.py`
- `refresh_graph(graph_model: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Refreshes the graph model.

### `graph_model/_items.py`
- `list_graph_models(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the graph models within a workspace.
- `execute_query(graph_model: str | UUID, query: str, workspace: Optional[str | UUID] = None) -> dict` — Executes a query on the specified graph model.
- `get_queryable_graph_type(graph_model: str | UUID, workspace: Optional[str | UUID] = None) -> dict` — Gets the current queryable graph type.

### `graphql/_items.py`
- `list_graphql_apis(workspace: Optional[str | UUID]) -> pd.DataFrame` — Shows the Graph QL APIs within a workspace.
- `create_graphql_api(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a GraphQL API.

### `key_vault/_secrets.py`
- `resolve_secret_name_and_version(key_vault_uri: str, secret_id: str) -> Tuple[str, str]`
- `get_secret(key_vault_uri: str, secret: str) -> Any` — Retrieves the latest version of a secret from the specified Azure Key Vault.
- `set_secret(key_vault_uri: str, name: str, value: Any)` — Sets a secret in the specified Azure Key Vault.
- `list_secrets(key_vault_uri: str) -> pd.DataFrame` — Lists all secrets in the specified Azure Key Vault.
- `list_secret_versions(key_vault_uri: str, secret: str) -> pd.DataFrame` — Lists all versions of a specific secret in the specified Azure Key Vault.
- `list_deleted_secrets(key_vault_uri: str) -> pd.DataFrame` — Lists all deleted secrets in the specified Azure Key Vault.
- `recover_deleted_secret(key_vault_uri: str, secret: str)` — Recovers a deleted secret in the specified Azure Key Vault.
- `purge_deleted_secret(key_vault_uri: str, secret: str)` — Permanently deletes the specified secret.
- `delete_secret(key_vault_uri: str, secret: str)` — Deletes a secret in the specified Azure Key Vault.
- `backup_secret(key_vault_uri: str, secret: str) -> bytes` — Backs up a secret from the specified Azure Key Vault.
- `restore_secret(key_vault_uri: str, backup_blob: bytes) -> dict` — Restores a backed up secret to the specified Azure Key Vault.
- `update_secret(key_vault_uri: str, secret: str, version: str, enabled: bool = None) -> dict` — Updates the attributes of a secret in the specified Azure Key Vault.

### `kql_dashboard/_items.py`
- `list_kql_dashboards(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the KQL dashboards within a workspace.
- `create_kql_dashboard(name: str, content: Optional[str] = None, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a KQL dashboard.
- `delete_kql_dashboard(kql_dashboard: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a KQL dashboard.

### `kql_dashboard/_workspace_monitoring_dashboard.py`
- `create_workspace_monitoring_dashboard(name: str = 'Fabric Workspace Monitoring Dashboard', workspace: Optional[str | UUID] = None)` — Creates a workspace monitoring dashboard based on `this <https://github.com/microsoft/fabric-toolbox/tree/main/monitorin

### `kql_database/_items.py`
- `list_kql_databases(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the KQL databases within a workspace.
- `_create_kql_database(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a KQL database.
- `delete_kql_database(kql_database: str | UUID, workspace: Optional[str | UUID] = None, **kwargs)` — Deletes a KQL database.
- `resolve_cluster_uri(kql_database: str | UUID, workspace: Optional[str | UUID] = None) -> str`

### `kql_queryset/_items.py`
- `list_kql_querysets(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the KQL querysets within a workspace.
- `create_kql_queryset(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a KQL queryset.
- `delete_kql_queryset(kql_queryset: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a KQL queryset.

### `lakehouse/_blobs.py`
- `_request_blob_api(request: str, method: str = 'get', payload: Optional[dict] = None, status_codes: int | List[int] = 200, uses_pagination: bool = False)`
- `list_blobs(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, container: Optional[str] = None) -> pd.DataFrame` — Returns a list of blobs for a given lakehouse.
- `recover_lakehouse_object(file_path: str, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Recovers an object (i.e. table, file, folder) in a lakehouse from a deleted state. Only `soft-deleted objects <https://l

### `lakehouse/_get_lakehouse_columns.py`
- `get_lakehouse_columns(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the tables and columns of a lakehouse and their respective properties. This function can be executed in either a P
- `add_column_metadata(table_name, schema_name, col_name, data_type)`

### `lakehouse/_get_lakehouse_tables.py`
- `get_lakehouse_tables(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, extended: bool = False, count_rows: bool = False, export: bool = False, exclude_shortcuts: bool = False) -> pd.DataFrame` — Shows the tables of a lakehouse and their respective properties. Option to include additional properties relevant to Dir

### `lakehouse/_helper.py`
- `is_v_ordered(table_name: str, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, schema: Optional[str] = None) -> bool` — Checks if a delta table is v-ordered.
- `delete_lakehouse(lakehouse: str | UUID, workspace: Optional[str | UUID] = None) -> None` — Deletes a lakehouse.
- `update_lakehouse(name: Optional[str] = None, description: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Updates a lakehouse.
- `load_table(table_name: str, file_path: str, mode: Literal['Overwrite', 'Append'], lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Loads a table into a lakehouse. Currently only files are supported, not folders.
- `read_vorder_tag(delta_log_path)`

### `lakehouse/_lakehouse.py`
- `list_lakehouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the lakehouses within a workspace.
- `lakehouse_attached() -> bool` — Identifies if a lakehouse is attached to the notebook.
- `_optimize_table(path)`
- `_vacuum_table(path, retain_n_hours)`
- `_collect_tables(tables, lakehouse, workspace) -> pd.DataFrame`
- `optimize_lakehouse_tables(tables: Optional[Union[str, List[str]]] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Runs the `OPTIMIZE <https://docs.delta.io/latest/optimizations-oss.html>`_ function over the specified lakehouse tables.
- `vacuum_lakehouse_tables(tables: Optional[Union[str, List[str]]] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, retain_n_hours: Optional[int] = None)` — Runs the `VACUUM <https://docs.delta.io/latest/delta-utility.html#remove-files-no-longer-referenced-by-a-delta-table>`_ 
- `run_table_maintenance(table_name: str, optimize: bool = False, v_order: bool = False, vacuum: bool = False, retention_period: Optional[str] = None, schema: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Runs table maintenance operations on the specified table within the lakehouse.
- `is_valid_format(time_string)`

### `lakehouse/_livy_sessions.py`
- `list_livy_sessions(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of livy sessions from the specified item identifier.

### `lakehouse/_materialized_lake_views.py`
- `refresh_materialized_lake_views(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Run on-demand Refresh MaterializedLakeViews job instance.
- `_get_materialized_lake_views_schedule(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Get the schedule details for the MaterializedLakeViews job instance.
- `_delete_materialized_lake_view_schedule(schedule_id: UUID, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Delete an existing Refresh MaterializedLakeViews schedule for a lakehouse.
- `create_materialized_lake_view(name: str, query: str, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, replace: bool = False, partition_columns: List[str] = None, test_run: bool = False) -> bool | None` — Creates a materialized lake view within a lakehouse.
- `view()`

### `lakehouse/_partitioning.py`
- `_get_partitions(table_name: str, schema_name: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)`
- `is_partitioned(table: str, schema: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> bool` — Checks if a delta table is partitioned.
- `list_partitioned_columns(table: str, schema: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> List[str]` — Lists the partitioned columns of a delta table.
- `is_over_partitioned(table: str, schema: Optional[str] = None, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, total_table_size_gb: int = 1000, average_partition_size_gb: int = 1) -> bool` — Checks if a delta table is over-partitioned.

### `lakehouse/_schemas.py`
- `is_schema_enabled(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> bool` — Indicates whether a lakehouse has schemas enabled.
- `list_schemas(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists the schemas within a Fabric lakehouse.
- `list_tables(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, schema: Optional[str | List[str]] = None) -> pd.DataFrame`
- `schema_exists(schema: str, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> bool` — Indicates whether the specified schema exists within a Fabric lakehouse.
- `create_schema(name: str, lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None)` — Creates a schema in a Fabric lakehouse.

### `lakehouse/_shortcuts.py`
- `create_shortcut_onelake(table_name: str, source_workspace: str | UUID, destination_lakehouse: Optional[str | UUID] = None, destination_workspace: Optional[str | UUID] = None, shortcut_name: Optional[str] = None, source_item: str | UUID = None, source_item_type: str = 'Lakehouse', source_path: str = 'Tables', destination_path: str = 'Tables', shortcut_conflict_policy: Optional[str] = None, **kwargs)` — Creates a `shortcut <https://learn.microsoft.com/fabric/onelake/onelake-shortcuts>`_ to a delta table in OneLake.
- `create_shortcut(shortcut_name: str, location: str, subpath: str, source: str, connection_id: str, lakehouse: Optional[str] = None, workspace: Optional[str] = None)` — Creates a `shortcut <https://learn.microsoft.com/fabric/onelake/onelake-shortcuts>`_ to an ADLS Gen2 or Amazon S3 source
- `delete_shortcut(shortcut_name: str, shortcut_path: str = 'Tables', lakehouse: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Deletes a shortcut.
- `reset_shortcut_cache(workspace: Optional[str | UUID] = None)` — Deletes any cached files that were stored while reading from shortcuts.
- `list_shortcuts(lakehouse: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None, path: Optional[str] = None) -> pd.DataFrame` — Shows all shortcuts which exist in a Fabric lakehouse and their properties.

### `managed_private_endpoint/_items.py`
- `create_managed_private_endpoint(name: str, target_private_link_resource_id: UUID, target_subresource_type: str, request_message: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a managed private endpoint.
- `list_managed_private_endpoints(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the managed private endpoints within a workspace.
- `delete_managed_private_endpoint(managed_private_endpoint: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric managed private endpoint.
- `list_managed_private_endpoint_fqdns(managed_private_endpoint: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of fully qualified domain names (FQDNs) associated with the specified managed private endpoint.

### `migration/_create_pqt_file.py`
- `create_pqt_file(dataset: str | UUID, workspace: Optional[str | UUID] = None, file_name: str = 'PowerQueryTemplate')` — Dynamically generates a `Power Query Template <https://learn.microsoft.com/power-query/power-query-template>`_ file base
- `create_pqt(table_map: dict, expr_map: dict, file_name: str)`
- `obj_to_dict(obj)`
- `__init__(QueryName, QueryGroupId = None, LastKnownIsParameter = None, LastKnownResultTypeName = None, LoadEnabled = True, IsHidden = False)`
- `__init__(DocumentLocale, EngineVersion, QueriesMetadata, QueryGroups = None)`

### `migration/_direct_lake_to_import.py`
- `migrate_direct_lake_to_import(dataset: str | UUID, workspace: Optional[str | UUID] = None, mode: str = 'import')` — Migrates a semantic model or specific table(s) from a Direct Lake mode to import or DirectQuery mode. After running this

### `migration/_migrate_calctables_to_lakehouse.py`
- `migrate_calc_tables_to_lakehouse(dataset: str, new_dataset: str, workspace: Optional[str | UUID] = None, new_dataset_workspace: Optional[str | UUID] = None, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Creates delta tables in your lakehouse based on the DAX expression of a calculated table in an import/DirectQuery semant
- `migrate_field_parameters(dataset: str, new_dataset: str, workspace: Optional[str | UUID] = None, new_dataset_workspace: Optional[str | UUID] = None)` — Migrates field parameters from one semantic model to another.
- `dyn_connect()`
- `dyn_connect()`

### `migration/_migrate_calctables_to_semantic_model.py`
- `migrate_calc_tables_to_semantic_model(dataset: str, new_dataset: str, workspace: Optional[str | UUID] = None, new_dataset_workspace: Optional[str | UUID] = None, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Creates new tables in the Direct Lake semantic model based on the lakehouse tables created using the 'migrate_calc_table
- `dyn_connect()`

### `migration/_migrate_model_objects_to_semantic_model.py`
- `migrate_model_objects_to_semantic_model(dataset: str, new_dataset: str, workspace: Optional[str | UUID] = None, new_dataset_workspace: Optional[str | UUID] = None)` — Adds the rest of the model objects (besides tables/columns) and their properties to a Direct Lake semantic model based o
- `dyn_connect()`
- `dyn_connect2()`

### `migration/_migrate_tables_columns_to_semantic_model.py`
- `migrate_tables_columns_to_semantic_model(dataset: str, new_dataset: str, workspace: Optional[str | UUID] = None, new_dataset_workspace: Optional[str | UUID] = None, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Adds tables/columns to the new Direct Lake semantic model based on an import/DirectQuery semantic model.
- `dyn_connect()`

### `migration/_migration_validation.py`
- `migration_validation(dataset: str, new_dataset: str, workspace: Optional[str] = None, new_dataset_workspace: Optional[str] = None) -> pd.DataFrame` — Shows the objects in the original semantic model and whether then were migrated successfully or not.
- `is_migrated(row)`

### `migration/_refresh_calc_tables.py`
- `refresh_calc_tables(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Recreates the delta tables in the lakehouse based on the DAX expressions stored as model annotations in the Direct Lake 
- `dyn_connect()`

### `mirrored_azure_databricks_catalog/_discover.py`
- `discover_catalogs(databricks_workspace_connection_id: UUID, workspace: Optional[str | UUID] = None, max_results: Optional[int] = None) -> pd.DataFrame` — Returns a list of catalogs from Unity Catalog.
- `discover_schemas(catalog: str, databricks_workspace_connection_id: UUID, workspace: Optional[str | UUID] = None, max_results: Optional[int] = None) -> pd.DataFrame` — Returns a list of schemas in the given catalog from Unity Catalog.
- `discover_tables(catalog: str, schema: str, databricks_workspace_connection_id: UUID, workspace: Optional[str | UUID] = None, max_results: Optional[int] = None) -> pd.DataFrame` — Returns a list of schemas in the given catalog from Unity Catalog.

### `mirrored_azure_databricks_catalog/_refresh_catalog_metadata.py`
- `refresh_catalog_metadata(mirrored_azure_databricks_catalog: str | UUID, workspace: Optional[str | UUID] = None)` — Refresh Databricks catalog metadata in mirroredAzureDatabricksCatalogs Item.

### `mirrored_database/_items.py`
- `list_mirrored_databases(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the mirrored databases within a workspace.
- `create_mirrored_database(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric mirrored database.
- `delete_mirrored_database(mirrored_database: str, workspace: Optional[str | UUID] = None)` — Deletes a mirrored database.
- `get_mirroring_status(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None) -> str` — Get the status of the mirrored database.
- `get_tables_mirroring_status(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Gets the mirroring status of the tables.
- `start_mirroring(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None)` — Starts the mirroring for a database.
- `stop_mirroring(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None)` — Stops the mirroring for a database.
- `get_mirrored_database_definition(mirrored_database: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True) -> dict` — Obtains the mirrored database definition.
- `update_mirrored_database_definition(mirrored_database: str | UUID, mirrored_database_content: dict, workspace: Optional[str | UUID] = None)` — Updates an existing notebook with a new definition.

### `mirrored_warehouse/_items.py`
- `list_mirrored_warehouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the mirrored warehouses within a workspace.

### `ml_experiment/_items.py`
- `list_ml_experiments(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the ML experiments within a workspace.
- `create_ml_experiment(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric ML experiment.
- `delete_ml_experiment(name: str, workspace: Optional[str | UUID] = None)` — Deletes a Fabric ML experiment.

### `ml_model/_functions.py`
- `list_ml_models(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the ML models within a workspace.
- `create_ml_model(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a Fabric ML model.
- `delete_ml_model(ml_model: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric ML model.
- `activate_ml_model_endpoint_version(ml_model: str | UUID, name: str, workspace: Optional[str | UUID] = None)` — Activates the specified model version endpoint.
- `deactivate_ml_model_endpoint_version(ml_model: str | UUID, name: str, workspace: Optional[str | UUID] = None)` — Deactivates the specified model version endpoint.
- `deactivate_all_ml_model_endpoint_versions(ml_model: str | UUID, workspace: Optional[str | UUID] = None)` — Deactivates the specified machine learning model and its version's endpoints.
- `list_ml_model_endpoint_versions(ml_model: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists all machine learning model endpoint versions.
- `score_ml_model_endpoint(ml_model: str | UUID, inputs: List[List[Any]], orientation: str = 'values', workspace: Optional[str | UUID] = None) -> dict` — Scores input data using the default version of the endpoint and returns results.
- `score_ml_model_endpoint_version(ml_model: str | UUID, name: str, inputs: List[List[Any]], orientation: str = 'values', workspace: Optional[str | UUID] = None) -> dict` — Scores input data using the default version of the endpoint and returns results.
- `_validate_orientation(orientation: str)`

### `mounted_data_factory/_items.py`
- `list_mounted_data_factories(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of mounted data factories from the specified workspace.
- `get_mounted_data_factory_definition(mounted_data_factory: str | UUID, workspace: Optional[str | UUID] = None) -> dict` — Returns the specified MountedDataFactory public definition.
- `delete_mounted_data_factory(mounted_data_factory: str | UUID, workspace: Optional[str | UUID])` — Deletes the specified mounted data factory.

### `notebook/_items.py`
- `get_notebook_definition_base(notebook_name: str, workspace: Optional[str | UUID] = None, format: Optional[str] = None) -> pd.DataFrame`
- `get_notebook_type(notebook_name: str, workspace: Optional[str | UUID] = None) -> str`
- `get_notebook_definition(notebook_name: str, workspace: Optional[str | UUID] = None, decode: bool = True, format: Optional[str] = None) -> str` — Obtains the notebook definition.
- `import_notebook_from_web(notebook_name: str, url: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None, overwrite: bool = False, folder: Optional[str | PathLike] = None)` — Creates a new notebook within a workspace based on a Jupyter notebook hosted in the web.
- `create_notebook(name: str, notebook_content: str, type: str = 'py', description: Optional[str] = None, workspace: Optional[str | UUID] = None, format: Optional[str] = None, folder: Optional[str | PathLike] = None)` — Creates a new notebook with a definition within a workspace.
- `update_notebook_definition(name: str, notebook_content: str, workspace: Optional[str | UUID] = None, format: Optional[str] = None)` — Updates an existing notebook with a new definition.
- `list_notebooks(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the notebooks within a workspace.
- `search_notebooks(search_string: str, notebook: Optional[str | UUID] = None, workspace: Optional[str | UUID | List[str | UUID]] = None) -> pd.DataFrame` — Searches notebooks within a workspace or across multiple workspaces for a given search string.

### `operations_agent/_items.py`
- `list_operations_agents(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of Operations Agents from the specified workspace.
- `delete_operations_agent(operations_agent: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes an Operations Agent from the specified workspace.

### `report/_download_report.py`
- `download_report(report: str | UUID, file_name: Optional[str] = None, download_type: Literal['LiveConnect', 'IncludeModel'] = 'LiveConnect', workspace: Optional[str | UUID] = None)` — Downloads the specified report from the specified workspace to a Power BI .pbix file.

### `report/_endorsement.py`
- `set_endorsement(report: str | UUID, endorsement: Literal['None', 'Promoted', 'Certified', 'Master data'], workspace: Optional[str | UUID] = None)` — Sets the endorsement status for a Power BI report.

### `report/_export_report.py`
- `export_report(report: str, export_format: str, file_name: Optional[str] = None, bookmark_name: Optional[str] = None, page_name: Optional[str] = None, visual_name: Optional[str] = None, report_filter: Optional[str] = None, workspace: Optional[str | UUID] = None, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Exports a Power BI report to a file in your lakehouse.

### `report/_generate_embed_token.py`
- `generate_embed_token(dataset_ids: List[UUID], report_ids: List[UUID])`

### `report/_generate_report.py`
- `create_report_from_reportjson(report: str, dataset: str | UUID, report_json: dict, theme_json: Optional[dict] = None, workspace: Optional[str | UUID] = None)` — Creates a report based on a report.json file (and an optional themes.json file).
- `update_report_from_reportjson(report: str | UUID, report_json: dict, workspace: Optional[str | UUID] = None)` — Updates a report based on a report.json file.
- `get_report_definition(report: str | UUID, workspace: Optional[str | UUID] = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Gets the collection of definition files of a report.
- `create_model_bpa_report(report: Optional[str] = icons.model_bpa_name, dataset: Optional[str] = icons.model_bpa_name, dataset_workspace: Optional[str | UUID] = None)` — Dynamically generates a Best Practice Analyzer report for analyzing semantic models.
- `_create_report(report: str, request_body: dict, dataset: str, dataset_workspace: Optional[str] = None, report_workspace: Optional[str] = None, overwrite: bool = False)`
- `_get_report(report: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame`

### `report/_items.py`
- `list_reports_base(report: Optional[str | UUID] = None, workspace: Optional[str | UUID] = None) -> pd.DataFrame`
- `list_reports(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of reports from the specified workspace.
- `get_report(report: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns the properties of a specific report from the specified workspace.

### `report/_paginated.py`
- `get_report_datasources(report: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns a list of data sources for the specified paginated report (RDL) from the specified workspace.

### `report/_report_bpa.py`
- `run_report_bpa(report: str, rules: Optional[pd.DataFrame] = None, workspace: Optional[str | UUID] = None, export: bool = False, return_dataframe: bool = False)` — Displays an HTML visualization of the results of the Best Practice Analyzer scan for a report.
- `execute_rule(row)`

### `report/_report_bpa_rules.py`
- `report_bpa_rules() -> pd.DataFrame` — Shows the default rules for the report BPA used by the run_report_bpa function.

### `report/_report_functions.py`
- `get_report_json(report: str, workspace: Optional[str | UUID] = None, save_to_file_name: Optional[str] = None) -> dict` — Gets the report.json file content of a Power BI report. This function only supports reports in the PBIR-Legacy format.
- `report_dependency_tree(workspace: Optional[str | UUID] = None)` — Prints a dependency between reports and semantic models.
- `clone_report(report: str, cloned_report: str, workspace: Optional[str | UUID] = None, target_workspace: Optional[str] = None, target_dataset: Optional[str] = None, target_dataset_workspace: Optional[str] = None)` — Clones a Power BI report.
- `launch_report(report: str, workspace: Optional[str | UUID] = None)` — Shows a Power BI report within a Fabric notebook.
- `list_report_pages(report: str, workspace: Optional[str | UUID] = None)` — Shows the properties of all pages within a Power BI report.
- `list_report_visuals(report: str, workspace: Optional[str | UUID] = None)` — Shows the properties of all visuals within a Power BI report.
- `list_report_bookmarks(report: str, workspace: Optional[str | UUID] = None)` — Shows the properties of all bookmarks within a Power BI report.
- `translate_report_titles(report: str, languages: Union[str, List[str]], workspace: Optional[str | UUID] = None)` — Dynamically generates new Power BI reports which have report titles translated into the specified language(s).

### `report/_report_helper.py`
- `generate_visual_file_path(page_file_path: str, visual_id: str) -> str`
- `resolve_visual_type(visual_type: str) -> str`
- `populate_custom_visual_display_names()`
- `find_entity_property_pairs(data, result = None, keys_path = None)`
- `_get_agg_type_mapping() -> dict` — This function extracts a mapping dictionary like this:
- `_get_expression(expr_json, agg_type_map)`
- `fetch_all_pages(start_url)`

### `report/_report_list_functions.py`
- `list_unused_objects_in_reports(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of all columns in the semantic model which are not used in any related Power BI reports (including dependen
- `_list_all_report_semantic_model_objects(dataset: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a unique list of all semantic model objects (columns, measures, hierarchies) which are used in all reports which l

### `report/_report_rebind.py`
- `report_rebind(report: str | UUID | List[str | UUID], dataset: str | UUID, report_workspace: Optional[str | UUID] = None, dataset_workspace: Optional[str | UUID] = None)` — Rebinds a report to a semantic model.
- `report_rebind_all(dataset: str | UUID, new_dataset: str | UUID, dataset_workspace: Optional[str | UUID] = None, new_dataset_workspace: Optional[str | UUID] = None, report_workspace: Optional[str | UUID | List[str | UUID]] = None)` — Rebinds all reports across the provided report workspaces which are bound to a specific semantic model to a new semantic

### `report/_reportwrapper.py`
- `connect_report(report: str | UUID, workspace: Optional[str | UUID] = None, readonly: bool = True, show_diffs: bool = True)` — Connects to the report.
- `__init__(report: str | UUID, workspace: Optional[str | UUID] = None, readonly: bool = True, show_diffs: bool = True)`
- `_ensure_pbir()`
- `get(file_path: str, json_path: Optional[str] = None, verbose: bool = True) -> dict | List[Tuple[str, dict]]` — Get the json content of the specified report definition file.
- `add(file_path: str, payload: dict | bytes)` — Add a new file to the report definition.
- `remove(file_path: str, json_path: Optional[str] = None, verbose = True)` — Removes a file from the report definition.
- `update(file_path: str, payload: dict | bytes)` — Updates the payload of a file in the report definition.
- `set_json(file_path: str, json_path: str, json_value: str | dict | List)` — Sets the JSON value of a file in the report definition. If the json_path does not exist, it will be created.
- `list_paths() -> pd.DataFrame` — List all file paths in the report definition.
- `_get_url(page_name: Optional[str] = None, visual_name: Optional[str] = None) -> str` — Gets the URL of the report. If specified, gets the URL of the specified page.
- `_resolve_page_name_and_display_name(page: str, return_error: bool = True) -> Tuple[str, str]` — Obtains the page name, page display name for a given page in a report.
- `resolve_page_name(page_display_name: str) -> str` — Obtains the page name, page display name, and the file path for a given page in a report.
- `resolve_page_display_name(page_name: str) -> str` — Obtains the page dispaly name.
- `_add_extended(dataframe)`
- `_visual_page_mapping() -> dict`
- `list_custom_visuals() -> pd.DataFrame` — Shows a list of all custom visuals used in the report.
- `list_report_filters(extended: bool = False) -> pd.DataFrame` — Shows a list of all report filters used in the report.
- `list_page_filters(extended: bool = False) -> pd.DataFrame` — Shows a list of all page filters used in the report.
- `list_visual_filters(extended: bool = False) -> pd.DataFrame` — Shows a list of all visual filters used in the report.
- `list_visual_interactions() -> pd.DataFrame` — Shows a list of all modified `visual interactions <https://learn.microsoft.com/power-bi/create-reports/service-reports-v
- `list_visual_calculations() -> pd.DataFrame` — Shows a list of all `visual calculations <https://learn.microsoft.com/power-bi/transform-model/desktop-visual-calculatio
- `list_pages() -> pd.DataFrame` — Shows a list of all pages in the report.
- `list_visuals() -> pd.DataFrame` — Shows a list of all visuals in the report.
- `list_visual_objects(extended: bool = False) -> pd.DataFrame` — Shows a list of all semantic model objects used in each visual in the report.
- `list_semantic_model_objects(extended: bool = False) -> pd.DataFrame` — Shows a list of all semantic model objects (measures, columns, hierarchies) that are used in the report and where the ob
- `_list_all_semantic_model_objects()`
- `list_bookmarks() -> pd.DataFrame` — Shows a list of all bookmarks in the report.
- `list_report_level_measures() -> pd.DataFrame` — Shows a list of all `report-level measures <https://learn.microsoft.com/power-bi/transform-model/desktop-measures#report
- `get_theme(theme_type: str = 'baseTheme') -> dict` — Obtains the theme file of the report.
- `set_theme(theme_file_path: Optional[str] = None, theme_json: Optional[dict] = None)` — Sets a custom theme for a report based on a theme .json file.
- `set_active_page(page_name: str)` — Sets the active page (first page displayed when opening a report) for a report.
- `set_page_type(page_name: str, page_type: str)` — Changes the page type of a report page.
- `set_page_visibility(page_name: str, hidden: bool)` — Sets whether a report page is visible or hidden.
- `hide_tooltip_drillthrough_pages()` — Hides all tooltip pages and drillthrough pages in a report.
- `disable_show_items_with_no_data()` — Disables the `show items with no data <https://learn.microsoft.com/power-bi/create-reports/desktop-show-items-no-data>`_
- `remove_unnecessary_custom_visuals()` — Removes any custom visuals within the report that are not used in the report.
- `migrate_report_level_measures(measures: Optional[str | List[str]] = None)` — Moves all report-level measures from the report to the semantic model on which the report is based.
- `_list_annotations() -> pd.DataFrame` — Shows a list of annotations in the report.
- `_add_image(image_path: str, resource_name: Optional[str] = None) -> str` — Add an image to the report definition. The image will be added to the StaticResources/RegisteredResources folder in the 
- `_remove_wallpaper(page: Optional[str | List[str]] = None)` — Remove the wallpaper image from a page.
- `_set_wallpaper_color(color_value: str, page: Optional[str | List[str]] = None, transparency: int = 0, theme_color_percent: float = 0.0)` — Set the wallpaper color of a page (or pages).
- `_set_wallpaper_image(image_path: str, page: Optional[str | List[str]] = None, transparency: int = 0, image_fit: Literal['Normal', 'Fit', 'Fill'] = 'Normal')` — Add an image as the wallpaper of a page.
- `_add_blank_page(name: str, width: int = 1280, height: int = 720, display_option: str = 'FitToPage')`
- `_add_page(payload: dict | bytes, generate_id: bool = True)` — Add a new page to the report.
- `_add_visual(page: str, payload: dict | bytes, generate_id: bool = True)` — Add a new visual to a page in the report.
- `_add_new_visual(page: str, type: str, x: int, y: int, height: int = 720, width: int = 1280)`
- `_update_to_theme_colors(mapping: dict[str, tuple[int, float]])` — Updates the report definition to use theme colors instead of hex colors.
- `_rename_fields(mapping: dict)` — Renames fields in the report definition based on the provided rename mapping.
- `_list_color_codes() -> List[str]` — Shows a list of all the hex color codes used in the report.
- `set_page_order(order: List[str])` — Set the page order of the report.
- `save_changes()`
- `close()`
- `is_valid(row)`
- `contains_key(data, keys_to_check)`
- `contains_key(data, keys_to_check)`
- `find_entity_property_pairs(data, result = None, keys_path = None)`
- `find_show_all_with_jsonpath(obj)`
- `check_validity(tom, row)`
- `update_refs(path_expr)`

### `report/_save_report.py`
- `save_report_as_pbip(report: str | UUID, workspace: Optional[str | UUID] = None, thick_report: bool = True, live_connect: bool = True, lakehouse: Optional[str | UUID] = None, lakehouse_workspace: Optional[str | UUID] = None)` — Saves a report as a .pbip file to the default lakehouse attached to the notebook.
- `add_files(name, type, object_workspace)`

### `report/_upgrade_to_pbir.py`
- `embed_report_save_in_edit_mode(embed_url, access_token: str) -> pd.DataFrame`
- `upgrade_to_pbir(report: Optional[str | UUID | List[str | UUID]] = None, workspace: Optional[str | UUID | List[str | UUID]] = None) -> pd.DataFrame` — Upgrades a Power BI report to the new `PBIR <https://powerbi.microsoft.com/blog/power-bi-enhanced-report-format-pbir-in-
- `check_upgrade_status(report_id, report_name, workspace_id, workspace_name, verbose = False, time_limit = 30)`

### `rti/_copilot.py`
- `nl_to_kql(kql_database: str | UUID, billing_item: str | UUID, billing_item_type: Literal['KQLQueryset', 'KQLDashboard', 'Eventhouse'], prompt: str, chat_messages: Optional[dict | List[dict]] = None, user_shots: Optional[List[dict]] = None, workspace: Optional[str | UUID] = None) -> str` — Returns a KQL query generated from natural language.

### `semantic_model/_caching.py`
- `enable_query_caching(dataset: str | UUID, workspace: Optional[str | UUID] = None, enable: bool = True)` — Enables or disables `query caching <http://aka.ms/queryCaching>`_ for a semantic model.

### `semantic_model/_copilot.py`
- `approved_for_copilot(dataset: str | UUID, approved_for_copilot: bool, workspace: Optional[str | UUID] = None)` — Turn on this setting to approve your model for Copilot use. This improves visibility in search results and removes the w
- `set_endorsement(dataset: str | UUID, endorsement: Literal['None', 'Promoted', 'Certified', 'Master data'], workspace: Optional[str | UUID] = None)` — Sets the endorsement status for a semantic model.
- `make_discoverable(dataset: str | UUID, make_discoverable: bool, workspace: Optional[str | UUID] = None)` — Allow users without access to this semantic model to discover it and request permissions to access the data. The semanti

### `semantic_model/_helper.py`
- `convert_column_data_type(str_type: str) -> str`
- `convert_sql_to_dax(sql: str, column_map: dict[str, str], default_table: str = 'summary', relationships: Optional[list[dict]] = None) -> str` — Translate a SQL aggregation expression into a DAX measure expression.
- `__init__(column_map: dict, default_table: str, rel_from_to: Set[Tuple[str, str]]) -> None`
- `lookup_column(table: Optional[str], name: str) -> Optional[str]` — Resolve a SQL column reference to its DAX form via ``column_map``.
- `_table_of_dax_ref(dax: str) -> Optional[str]` — Extract the table name from a DAX ``'table'[column]`` reference.
- `emit(node) -> str`
- `_emit_column(node: 'exp.Column') -> str`
- `_emit_div(node: 'exp.Div') -> str`
- `_emit_count(node: 'exp.Count') -> str`
- `_count_distinct_case(case_node: 'exp.Case') -> Optional[str]` — Translate ``COUNT(DISTINCT CASE WHEN cond THEN col END)``.
- `_emit_case(node: 'exp.Case') -> str`
- `_emit_if(node: 'exp.If') -> str`
- `_emit_filter(node: 'exp.Filter') -> str`
- `_emit_window(node: 'exp.Window') -> str`
- `_emit_unbounded_window(body_node, body_dax: str) -> str` — Emit DAX for ``<agg>(...) OVER ()`` — no partition, order, or frame.
- `_select_iter_table(node) -> str` — Choose the iterator table for ``node`` (same logic as ``_emit_iterator``).
- `_emit_anonymous(node: 'exp.Anonymous') -> str`
- `_emit_agg(func: str, arg) -> str` — Emit ``SUM`` / ``AVERAGE`` / ``MIN`` / ``MAX`` over ``arg``.
- `_emit_agg_column(col: 'exp.Column') -> str` — Emit a column reference suitable as the sole argument to a scalar aggregation.
- `_collect_additive(node)` — Split ``node`` on top-level ``+`` / ``-`` into ``(sign, sub-node)``.
- `walk(n, sign)`
- `_emit_distributed(func: str, terms: list) -> str`
- `_emit_iterator(func: str, term) -> str` — Emit ``SUMX`` / ``AVERAGEX`` / ``MINX`` / ``MAXX`` over ``term``.
- `convert_format_from_databricks(fmt: dict = None) -> str | None` — Convert Databricks metric view format dictionary into a Power BI format string.
- `get_currency_symbol(code: str) -> str`
- `build_decimal_part(decimal_info: dict, abbreviation: str) -> str`
- `build_scientific(decimal_info: dict) -> str`
- `apply_grouping(base: str, hide_group_separator: bool) -> str`
- `apply_compact(base: str, abbreviation: str) -> str`

### `semantic_model/_mini.py`
- `mini_model_manager(dataset: str | UUID, workspace: Optional[str | UUID] = None)` — Opens an interactive UI for creating and editing mini models (perspectives)
- `_render_mini_model_ui(model_name, workspace_name, tables, perspectives, roles)` — Renders the interactive mini model manager HTML UI.
- `_child_rows(role, items, label)`

### `semantic_model/_mini_models.py`
- `list_mini_models(dataset: str | UUID, workspace: Optional[str | UUID] = None, show_filters: bool = False) -> pd.DataFrame`
- `_get_master_model(dataset: str | UUID, workspace: Optional[str | UUID] = None, show_filters: bool = False) -> pd.DataFrame`

### `semantic_model/_perspective_editor.py`
- `perspective_editor(dataset: str | UUID, workspace: Optional[str | UUID] = None, dark_mode: bool = False)` — Generates an interactive editor for managing perspectives within a semantic model.
- `_membership_for_save(selected)`
- `_on_run(change)`

### `semantic_model/_vertipaq_analyzer.py`
- `get_run_id(lakehouse, schema, workspace, save_table_name)`
- `create_sql_query(columns, schema_name, table_name)`
- `calc_missing_rows_dax(from_table: str, from_column: str, to_table: str, to_column: str, is_active: bool, dataset_id: UUID, workspace_id: UUID)`
- `format_bytes(size, decimals = 2)` — Convert bytes to a human-readable format (KB, MB, GB, etc.)
- `cast_to_type(value, type_)`
- `vertipaq_analyzer(dataset: str | UUID, workspace: Optional[str | UUID] = None, export: Optional[Literal['table']] = None, read_stats_from_data: bool = False, export_lakehouse: Optional[str | UUID] = None, export_workspace: Optional[str | UUID] = None, export_schema: Optional[str] = None) -> dict[str, pd.DataFrame]` — Displays an HTML visualization of the `Vertipaq Analyzer <https://www.sqlbi.com/tools/vertipaq-analyzer/>`_ statistics f
- `visualize_vertipaq(dataframes, dataset_name, vertipaq_map = None, default_sort = None)`
- `import_vertipaq_analyzer(folder_path: str, file_name: str)` — Imports and visualizes the vertipaq analyzer info from a saved .zip file in your lakehouse.
- `_style_columns_based_on_types(df: pd.DataFrame, column_type_mapping)`
- `create_dfs(column_formatting: str = 'format')`

### `snowflake_database/_items.py`
- `list_snowflake_databases(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the snowflake databases within a workspace.
- `delete_snowflake_database(snowflake_database: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric snowflake database.

### `spark/_items.py`
- `list_custom_pools(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists all `custom pools <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>`_ within a works
- `create_custom_pool(pool_name: str, node_size: str, min_node_count: int, max_node_count: int, min_executors: int, max_executors: int, node_family: str = 'MemoryOptimized', auto_scale_enabled: bool = True, dynamic_executor_allocation_enabled: bool = True, workspace: Optional[str | UUID] = None)` — Creates a `custom pool <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>`_ within a worksp
- `update_custom_pool(pool_name: str, node_size: Optional[str] = None, min_node_count: Optional[int] = None, max_node_count: Optional[int] = None, min_executors: Optional[int] = None, max_executors: Optional[int] = None, node_family: Optional[str] = None, auto_scale_enabled: Optional[bool] = None, dynamic_executor_allocation_enabled: Optional[bool] = None, workspace: Optional[str | UUID] = None)` — Updates the properties of a `custom pool <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>
- `delete_custom_pool(pool_name: str, workspace: Optional[str | UUID] = None)` — Deletes a `custom pool <https://learn.microsoft.com/fabric/data-engineering/create-custom-spark-pools>`_ within a worksp
- `get_spark_settings(workspace: Optional[str | UUID] = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Shows the spark settings for a workspace.
- `update_spark_settings(automatic_log_enabled: Optional[bool] = None, high_concurrency_enabled: Optional[bool] = None, customize_compute_enabled: Optional[bool] = None, default_pool_name: Optional[str] = None, max_node_count: Optional[int] = None, max_executors: Optional[int] = None, environment_name: Optional[str] = None, runtime_version: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates the spark settings for a workspace.

### `sql_database/_items.py`
- `create_sql_database(name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a SQL database.
- `delete_sql_database(sql_database: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a SQL Database.
- `list_sql_databases(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists all SQL databases in the Fabric workspace.
- `revalidate_cmk(sql_database: str | UUID, workspace: Optional[str | UUID] = None)` — Revalidates the Customer Managed Key (CMK) for the specified SQL database.
- `list_restorable_deleted_databases(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists restorable deleted SQL databases in the Fabric workspace.
- `get_sql_database_tables(sql_database: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the tables in the Fabric SQLDabatse. This function is based on INFORMATION_SCHEMA.TABLES.
- `get_sql_database_columns(sql_database: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the columns in each table within the Fabric SQLDabatase. This function is based on INFORMATION_SCHEMA.CO

### `sql_database/_mirroring.py`
- `start_mirroring(sql_database: str | UUID, workspace: Optional[str | UUID] = None)` — Starts data mirroring for the specified SQL Database.
- `stop_mirroring(sql_database: str | UUID, workspace: Optional[str | UUID] = None)` — Stops data mirroring for the specified SQL Database.

### `sql_endpoint/_items.py`
- `list_sql_endpoints(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the SQL endpoints within a workspace.
- `refresh_sql_endpoint_metadata(item: str | UUID, type: Literal['Lakehouse', 'MirroredDatabase'], workspace: Optional[str | UUID] = None, timeout_unit: Literal['Seconds', 'Minutes', 'Hours', 'Days'] = 'Minutes', timeout_value: int = 15, recreate_tables: bool = False) -> pd.DataFrame` — Refreshes the metadata of a SQL endpoint.

### `surge_protection/_items.py`
- `_surge_api(capacity, url, payload, method = 'get', status_code = 200, return_json = True)`
- `get_workspace_consumption_rules(capacity: str | UUID = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Retrieves the workspace consumption surge protection rules for the specified capacity.
- `get_background_operation_rules(capacity: str | UUID = None, return_dataframe: bool = True) -> pd.DataFrame | dict` — Retrieves the background operation surge protection rules for the specified capacity.
- `set_workspace_consumption_rules(capacity: str | UUID = None, rejection_threshold: int = 75, block_duration_hours: int = 24, block_indefinitely: bool = False) -> dict` — Sets the workspace consumption surge protection rules for the specified capacity.
- `set_background_operation_rules(capacity: str | UUID = None, rejection_threshold: int = 75, recovery_threshold: int = 25) -> dict` — Sets the background operation surge protection rules for the specified capacity.
- `delete_workspace_consumption_rules(capacity: str | UUID = None)` — Deletes the workspace consumption surge protection rules for the specified capacity.
- `delete_background_operation_rules(capacity: str | UUID = None)` — Deletes the background operation surge protection rules for the specified capacity.

### `theme/_org_themes.py`
- `init_pbi_url_prefix()`
- `list_org_themes() -> pd.DataFrame` — Lists all `organizational themes <https://www.linkedin.com/pulse/organizational-themes-preview-pbicorevisuals-j7jxe/>`_ 
- `resolve_theme_id(theme: str | UUID)` — Resolves the ID of an organization theme by its name or ID.
- `get_org_theme_json(theme: str | UUID) -> dict` — Retrieves the JSON representation of an organization theme by its name or ID.
- `delete_org_theme(theme: str | UUID) -> None` — Deletes an organization theme by its name or ID.

### `tom/_model.py`
- `connect_semantic_model(dataset: str | UUID, readonly: bool = True, workspace: Optional[str | UUID] = None) -> Iterator[TOMWrapper]` — Connects to the Tabular Object Model (TOM) within a semantic model.
- `__init__(dataset, workspace, readonly)`
- `all_columns()` — Outputs a list of all columns within all tables in the semantic model.
- `all_calculated_columns()` — Outputs a list of all calculated columns within all tables in the semantic model.
- `all_calculated_tables()` — Outputs a list of all calculated tables in the semantic model.
- `all_calculation_groups()` — Outputs a list of all calculation groups in the semantic model.
- `all_functions()` — Outputs a list of all user-defined functions in the semantic model.
- `all_measures()` — Outputs a list of all measures in the semantic model.
- `all_partitions()` — Outputs a list of all partitions in the semantic model.
- `all_hierarchies()` — Outputs a list of all hierarchies in the semantic model.
- `all_levels()` — Outputs a list of all levels in the semantic model.
- `all_calculation_items()` — Outputs a list of all calculation items in the semantic model.
- `all_rls()` — Outputs a list of all row level security expressions in the semantic model.
- `add_measure(table_name: str, measure_name: str, expression: str, format_string: Optional[str] = None, hidden: bool = False, description: Optional[str] = None, display_folder: Optional[str] = None, format_string_expression: Optional[str] = None, data_category: Optional[str] = None, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None, detail_rows_expression: Optional[str] = None)` — Adds a measure to the semantic model.
- `add_calculated_table_column(table_name: str, column_name: str, source_column: str, data_type: str, format_string: Optional[str] = None, hidden: bool = False, description: Optional[str] = None, display_folder: Optional[str] = None, data_category: Optional[str] = None, key: bool = False, summarize_by: Optional[str] = None, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds a calculated table column to a calculated table within a semantic model.
- `add_data_column(table_name: str, column_name: str, source_column: str, data_type: str, format_string: Optional[str] = None, hidden: bool = False, description: Optional[str] = None, display_folder: Optional[str] = None, data_category: Optional[str] = None, key: bool = False, summarize_by: Optional[str] = None, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds a data column to a table within a semantic model.
- `add_calculated_column(table_name: str, column_name: str, expression: str, data_type: str, format_string: Optional[str] = None, hidden: bool = False, description: Optional[str] = None, display_folder: Optional[str] = None, data_category: Optional[str] = None, key: bool = False, summarize_by: Optional[str] = None, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds a calculated column to a table within a semantic model.
- `add_calculation_item(table_name: str, calculation_item_name: str, expression: str, ordinal: Optional[int] = None, description: Optional[str] = None, format_string_expression: Optional[str] = None)` — Adds a `calculation item <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.calculationitem?view
- `add_role(role_name: str, model_permission: Optional[str] = None, description: Optional[str] = None)` — Adds a role to a semantic model.
- `set_compatibility_level(compatibility_level: int)` — Sets compatibility level of the semantic model
- `delete_user_defined_function(name: str)`
- `set_user_defined_function(name: str, expression: str)` — Sets the definition of a `user-defined <https://learn.microsoft.com/en-us/dax/best-practices/dax-user-defined-functions#
- `set_rls(role_name: str, table_name: str, filter_expression: str)` — Sets the row level security permissions for a table within a role.
- `set_ols(role_name: str, table_name: str, column_name: Optional[str] = None, permission: Literal['Default', 'None', 'Read'] = 'Default')` — Sets the object level security permissions for a column within a role.
- `add_hierarchy(table_name: str, hierarchy_name: str, columns: List[str], levels: Optional[List[str]] = None, hierarchy_description: Optional[str] = None, hierarchy_hidden: bool = False, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds a `hierarchy <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.hierarchy?view=analysisservices-dot
- `add_relationship(from_table: str, from_column: str, to_table: str, to_column: str, from_cardinality: str, to_cardinality: str, cross_filtering_behavior: Optional[str] = None, is_active: bool = True, security_filtering_behavior: Optional[str] = None, rely_on_referential_integrity: bool = False)` — Adds a `relationship <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.singlecolumnrelationship
- `add_calculation_group(name: str, precedence: int, description: Optional[str] = None, hidden: bool = False, column_name: str = 'Name')` — Adds a `calculation group <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.calculationgroup?vi
- `add_expression(name: str, expression: str, description: Optional[str] = None, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds an `expression <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.namedexpression?view=anal
- `add_translation(language: str)` — Adds a `translation language <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.culture?view=ana
- `add_perspective(perspective_name: str)` — Adds a `perspective <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.perspective?view=analysisservices
- `add_m_partition(table_name: str, partition_name: str, expression: str, mode: Optional[str] = None, description: Optional[str] = None)` — Adds an M-partition to a table within a semantic model.
- `add_entity_partition(table_name: str, entity_name: str, expression: Optional[str] = None, description: Optional[str] = None, schema_name: str = None)` — Adds an entity partition to a table within a semantic model.
- `set_alternate_of(table_name: str, column_name: str, summarization_type: str, base_table: str, base_column: Optional[str] = None)` — Sets the `alternate of <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.alternateof?view=analy
- `remove_alternate_of(table_name: str, column_name: str)` — Removes the `alternate of <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.alternateof?view=an
- `get_annotations(object) -> 'Microsoft.AnalysisServices.Tabular.Annotation'` — Shows all `annotations <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.annotation?view=analysisservic
- `set_annotation(object, name: str, value: str)` — Sets an `annotation <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.annotation?view=analysisservices-
- `get_annotation_value(object, name: str)` — Obtains the `annotation <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.annotation?view=analysisservi
- `remove_annotation(object, name: str)` — Removes an `annotation <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.annotation?view=analysisservic
- `clear_annotations(object)` — Removes all `annotations <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.annotation?view=analysisserv
- `get_extended_properties(object) -> 'Microsoft.AnalysisServices.Tabular.ExtendedProperty'` — Retrieves all `extended properties <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.extendedpr
- `set_extended_property(object, extended_property_type: str, name: str, value: str)` — Sets an `extended property <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.extendedproperty?v
- `get_extended_property_value(object, name: str)` — Retrieves the value of an `extended property <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.
- `remove_extended_property(object, name: str)` — Removes an `extended property <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.extendedpropert
- `clear_extended_properties(object)` — Removes all `extended properties <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.extendedprop
- `_valid_perspective_objects()`
- `in_perspective(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy'], perspective_name: str)` — Indicates whether an object is contained within a given `perspective <https://learn.microsoft.com/dotnet/api/microsoft.a
- `add_to_perspective(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy'], perspective_name: str, include_all: bool = True)` — Adds an object to a `perspective <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.perspective?view=ana
- `remove_from_perspective(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy'], perspective_name: str)` — Removes an object from a `perspective <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.perspective?vie
- `_valid_translation_objects()`
- `set_translation(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy', 'TOM.Level'], language: str, property: str, value: str)` — Sets a `translation <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.culture?view=analysisserv
- `remove_translation(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy', 'TOM.Level'], language: str, property: str = 'Name')` — Removes an object's `translation <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.culture?view
- `remove_object(object)` — Removes an object from a semantic model.
- `used_in_relationships(object: Union['TOM.Table', 'TOM.Column'])` — Shows all `relationships <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.singlecolumnrelation
- `used_in_levels(column: 'TOM.Column')` — Shows all `levels <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.level?view=analysisservices-dotnet>
- `used_in_hierarchies(column: 'TOM.Column')` — Shows all `hierarchies <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.hierarchy?view=analysisservice
- `used_in_sort_by(column: 'TOM.Column')` — Shows all columns in which a column is used for sorting.
- `used_in_rls(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure'], dependencies: pd.DataFrame)` — Identifies the row level security `filter expressions <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices
- `used_in_data_coverage_definition(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure'], dependencies: pd.DataFrame)` — Identifies the ... which reference a given object.
- `used_in_calc_item(object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure'], dependencies: pd.DataFrame)` — Identifies the ... which reference a given object.
- `all_hybrid_tables()` — Outputs the `hybrid tables <https://learn.microsoft.com/power-bi/connect-data/service-dataset-modes-understand#hybrid-ta
- `all_date_tables()` — Outputs the tables which are marked as `date tables <https://learn.microsoft.com/power-bi/transform-model/desktop-date-t
- `is_hybrid_table(table_name: str)` — Identifies if a table is a `hybrid table <https://learn.microsoft.com/power-bi/connect-data/service-dataset-modes-unders
- `is_date_table(table_name: str)` — Identifies if a table is marked as a `date tables <https://learn.microsoft.com/power-bi/transform-model/desktop-date-tab
- `mark_as_date_table(table_name: str, column_name: str, validate: bool = False)` — Marks a table as a `date table <https://learn.microsoft.com/power-bi/transform-model/desktop-date-tables>`_.
- `mark_primary_keys()` — Identifies all primary key columns in the semantic model (columns used on the "one" side of a relationship)
- `hide_key_columns()` — Hides all columns in the semantic model that are used in a relationship and have an
- `has_aggs()` — Identifies if a semantic model has any `aggregations <https://learn.microsoft.com/power-bi/transform-model/aggregations-
- `is_agg_table(table_name: str)` — Identifies if a table has `aggregations <https://learn.microsoft.com/power-bi/transform-model/aggregations-advanced>`_.
- `has_hybrid_table()` — Identifies if a semantic model has a `hybrid table <https://learn.microsoft.com/power-bi/connect-data/service-dataset-mo
- `has_date_table()` — Identifies if a semantic model has a table marked as a `date table <https://learn.microsoft.com/power-bi/transform-model
- `is_direct_lake()` — Identifies if a semantic model is in `Direct Lake <https://learn.microsoft.com/fabric/get-started/direct-lake-overview>`
- `is_field_parameter(table_name: str)` — Identifies if a table is a `field parameter <https://learn.microsoft.com/power-bi/create-reports/power-bi-field-paramete
- `is_auto_date_table(table_name: str)` — Identifies if a table is an `auto date/time table <https://learn.microsoft.com/power-bi/transform-model/desktop-auto-dat
- `set_kpi(measure_name: str, target: Union[int, float, str], lower_bound: float, upper_bound: float, lower_mid_bound: Optional[float] = None, upper_mid_bound: Optional[float] = None, status_type: Optional[str] = None, status_graphic: Optional[str] = None)` — Sets the properties to add/update a `KPI <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.kpi?view=ana
- `set_aggregations(table_name: str, agg_table_name: str)` — Sets the `aggregations <https://learn.microsoft.com/power-bi/transform-model/aggregations-advanced>`_ (alternate of) for
- `set_is_available_in_mdx(table_name: str, column_name: str, value: bool = False)` — Sets the `IsAvailableInMDX <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.column.isavailable
- `set_summarize_by(table_name: str, column_name: str, value: Optional[str] = None)` — Sets the `SummarizeBy <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.column.summarizeby?view
- `set_direct_lake_behavior(direct_lake_behavior: str)` — Sets the `Direct Lake Behavior <https://learn.microsoft.com/fabric/get-started/direct-lake-overview#fallback-behavior>`_
- `add_table(name: str, description: Optional[str] = None, data_category: Optional[str] = None, hidden: bool = False, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds a table to the semantic model.
- `add_calculated_table(name: str, expression: str, description: Optional[str] = None, data_category: Optional[str] = None, hidden: bool = False, lineage_tag: Optional[str] = None, source_lineage_tag: Optional[str] = None)` — Adds a calculated table to the semantic model.
- `add_field_parameter(table_name: str, objects: List[str], object_names: List[str] = None, hierarchy_names: List[str] = None)` — Adds a `field parameter <https://learn.microsoft.com/power-bi/create-reports/power-bi-field-parameters>`_ to the semanti
- `remove_vertipaq_annotations()` — Removes the annotations set using the set_vertipaq_annotations function.
- `set_vertipaq_annotations()` — Saves Vertipaq Analyzer statistics as annotations on objects in the semantic model.
- `row_count(object: Union['TOM.Partition', 'TOM.Table'])` — Obtains the row count of a table or partition within a semantic model.
- `records_per_segment(object: 'TOM.Partition')` — Obtains the records per segment of a partition within a semantic model.
- `used_size(object: Union['TOM.Hierarchy', 'TOM.Relationship'])` — Obtains the used size of a hierarchy or relationship within a semantic model.
- `data_size(column: 'TOM.Column')` — Obtains the data size of a column within a semantic model.
- `dictionary_size(column: 'TOM.Column')` — Obtains the dictionary size of a column within a semantic model.
- `total_size(object: Union['TOM.Table', 'TOM.Column'])` — Obtains the data size of a table/column within a semantic model.
- `cardinality(column: 'TOM.Column')` — Obtains the cardinality of a column within a semantic model.
- `depends_on(object, dependencies: pd.DataFrame)` — Obtains the objects on which the specified object depends.
- `referenced_by(object, dependencies: pd.DataFrame)` — Obtains the objects which reference the specified object.
- `_get_expression(object)` — Helper function to get the expression for any given TOM object.
- `fully_qualified_measures(object: 'TOM.Measure', dependencies: pd.DataFrame)` — Obtains all fully qualified measure references for a given object.
- `unqualified_columns(object, dependencies: pd.DataFrame)` — Obtains all unqualified column references for a given object.
- `is_direct_lake_using_view()` — Identifies whether a semantic model is in Direct lake mode and uses views from the lakehouse.
- `has_incremental_refresh_policy(object)` — Identifies whether a table has an `incremental refresh <https://learn.microsoft.com/power-bi/connect-data/incremental-re
- `show_incremental_refresh_policy(table_name: str)` — Prints the `incremental refresh <https://learn.microsoft.com/power-bi/connect-data/incremental-refresh-overview>`_ polic
- `update_incremental_refresh_policy(table_name: str, incremental_granularity: str, incremental_periods: int, rolling_window_granularity: str, rolling_window_periods: int, only_refresh_complete_days: bool = False, detect_data_changes_column: Optional[str] = None)` — Updates the `incremental refresh <https://learn.microsoft.com/power-bi/connect-data/incremental-refresh-overview>`_ poli
- `add_incremental_refresh_policy(table_name: str, column_name: str, start_date: str, end_date: str, incremental_granularity: str, incremental_periods: int, rolling_window_granularity: str, rolling_window_periods: int, only_refresh_complete_days: bool = False, detect_data_changes_column: Optional[str] = None)` — Adds an `incremental refresh <https://learn.microsoft.com/power-bi/connect-data/incremental-refresh-overview>`_ policy f
- `apply_refresh_policy(table_name: str, effective_date: Optional[datetime] = None, refresh: bool = True, max_parallelism: Optional[int] = 0)` — `Applies the incremental refresh <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.table.applyr
- `set_data_coverage_definition(table_name: str, partition_name: str, expression: str)` — Sets the `data coverage definition <https://learn.microsoft.com/analysis-services/tom/table-partitions?view=asallproduct
- `set_encoding_hint(table_name: str, column_name: str, value: str)` — Sets the `encoding hint <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.encodinghinttype?view
- `set_data_type(table_name: str, column_name: str, value: str)` — Sets the `data type <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.datatype?view=analysisservices-do
- `add_time_intelligence(measure_name: str, date_table: str, time_intel: Union[str, List[str]])` — Adds time intelligence measures
- `update_m_partition(table_name: str, partition_name: str, expression: Optional[str] = None, mode: Optional[str] = None, description: Optional[str] = None)` — Updates an M partition for a table within a semantic model.
- `update_measure(measure_name: str, expression: Optional[str] = None, format_string: Optional[str] = None, hidden: Optional[bool] = None, description: Optional[str] = None, display_folder: Optional[str] = None, format_string_expression: Optional[str] = None)` — Updates a measure within a semantic model.
- `update_column(table_name: str, column_name: str, source_column: Optional[str] = None, data_type: Optional[str] = None, expression: Optional[str] = None, format_string: Optional[str] = None, hidden: Optional[bool] = None, description: Optional[str] = None, display_folder: Optional[str] = None, data_category: Optional[str] = None, key: Optional[bool] = None, summarize_by: Optional[str] = None, is_nullable: Optional[bool] = None, is_available_in_mdx: Optional[bool] = None)` — Updates a column within a semantic model.
- `update_role(role_name: str, model_permission: Optional[str] = None, description: Optional[str] = None)` — Updates a role within a semantic model.
- `update_calculation_item(table_name: str, calculation_item_name: str, expression: Optional[str] = None, ordinal: Optional[int] = None, description: Optional[str] = None, format_string_expression: Optional[str] = None)` — Updates a calculation item within a semantic model.
- `set_sort_by_column(table_name: str, column_name: str, sort_by_column: str)` — Sets the sort by column for a column in a semantic model.
- `remove_sort_by_column(table_name: str, column_name: str)` — Removes the sort by column for a column in a semantic model.
- `is_calculated_column(table_name: str, column_name: str)` — Identifies if a column is a calculated column.
- `is_calculated_table(table_name: str)` — Identifies if a table is a calculated table.
- `update_lineage_tags()` — Adds lineage and source lineage tags for relevant semantic model objects if they do not exist. Also updates schema name 
- `add_changed_property(object, property: str)` — Adds a `ChangedProperty <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.changedproperty.prope
- `remove_changed_property(object, property: str)` — Removes a `ChangedProperty <https://learn.microsoft.com/dotnet/api/microsoft.analysisservices.tabular.changedproperty.pr
- `generate_measure_descriptions(measure_name: Optional[str | List[str]] = None, max_batch_size: Optional[int] = 1) -> pd.DataFrame` — Auto-generates descriptions for measures using an LLM. This function requires a paid F-sku (Fabric) of F64 or higher.
- `set_value_filter_behavior(value_filter_behavior: Literal['Automatic', 'Independent', 'Coalesced'] = 'Automatic')` — Sets the `Value Filter Behavior <https://learn.microsoft.com/power-bi/transform-model/value-filter-behavior>`_ property 
- `add_role_member(role_name: str, member: str | List[str], role_member_type: Optional[str] = 'User')` — Adds an external model role member (AzureAD) to a role.
- `remove_role_member(role_name: str, member: str | List[str])` — Removes an external model role member (AzureAD) from a role.
- `get_bim() -> dict` — Retrieves the .bim file for the semantic model.
- `clear_linguistic_schema(culture: str)` — Clears the linguistic schema for a given culture.
- `get_linguistic_schema(culture: str) -> dict` — Obtains the linguistic schema for a given culture.
- `_reduce_model(perspective_name: str)` — Reduces a model's objects based on a perspective. Adds the dependent objects within a perspective to that perspective.
- `convert_direct_lake_to_import(table_name: str, entity_name: Optional[str] = None, schema: Optional[str] = None, source: Optional[str | UUID] = None, source_type: str = 'Lakehouse', source_workspace: Optional[str | UUID] = None)` — Converts a Direct Lake table's partition to an import-mode partition.
- `copy_object(object, target_dataset: str | UUID, target_workspace: Optional[str | UUID] = None, readonly: bool = False)` — Copies a semantic model object from the current semantic model to the target semantic model.
- `format_dax(object: Optional[Union['TOM.Measure', 'TOM.CalcultedColumn', 'TOM.CalculationItem', 'TOM.CalculatedTable', 'TOM.TablePermission']] = None)` — Formats the DAX expressions of measures, calculated columns, calculation items, calculated tables and row level security
- `get_linguistic_schema(culture: str) -> dict` — Obtains the linguistic schema for a given culture.
- `_add_linguistic_schema(culture: str)`
- `_get_synonym_info(lm: dict, object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy'], synonym_name: str)`
- `set_synonym(culture: str, object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy'], synonym_name: str, weight: Optional[Decimal] = None)` — Sets a synonym for a table/column/measure/hierarchy in the linguistic schema of the semantic model. This function is cur
- `delete_synonym(culture: str, object: Union['TOM.Table', 'TOM.Column', 'TOM.Measure', 'TOM.Hierarchy'], synonym_name: str)` — Deletes a synonym for a table/column/measure/hierarchy in the linguistic schema of the semantic model. This function is 
- `_lock_linguistic_schema(culture: str)`
- `_unlock_linguistic_schema(culture: str)`
- `_export_linguistic_schema(culture: str, file_path: str)`
- `_import_linguistic_schema(file_path: str)`
- `_extract_expression_list(expression) -> List` — Finds the pattern for DL/SQL & DL/OL expressions in the semantic model.
- `_get_direct_lake_expressions() -> dict`
- `get_direct_lake_sources() -> List[dict]` — Retrieves a list of the Direct Lake sources used in a semantic model, including their type, workspace, and whether they 
- `_create_mlvs_based_on_filters(filters: dict, schema: str)` — Create materialized lake views for a filtered subset of a Direct Lake semantic model.
- `get_mini_model_properties() -> dict` — Retrieves the properties of the mini model (if the semantic model is a mini model).
- `is_mini_model() -> bool` — Identifies whether the semantic model is a mini model (and is derived from a master model).
- `close()`
- `add_table_if_not_in_perspective(object)`
- `resolve_object(o)` — Resolves an object string to a Measure or Column.
- `create_pattern(tableList, b)`
- `add_to_result(table_name, object_name, object_type, rows)`
- `_generate_m_expression(workspace_id, artifact_id, artifact_type, table_name, schema_name, m_filter)` — Generates the M expression for the import partition. Adds a rename step if any columns have been renamed in the model.
- `add_entity(entity, conecptual_entity, conceptual_property)`
- `add_relationship(rel_key, table_name, t_name, o_name)`
- `get_unique_entity_key(object, object_type, entities)`
- `_process_dax_objects(object_type, model_accessor = None)`

### `variable_library/_functions.py`
- `get_variable_library(variable_library: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns properties of the specified variable library.
- `list_variable_libraries(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the variable libraries within a workspace.
- `delete_variable_library(variable_library: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a variable library.
- `get_variable_library_definition(variable_library: str | UUID, workspace: Optional[str | UUID] = None, decode: bool = True, return_dataframe: bool = False) -> dict | pd.DataFrame` — Gets the definition of a variable library.
- `list_variables(variable_library: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists the variables in a variable library.
- `get_variable_values(variable_names: List[str], variable_library: Union[str, UUID], workspace: Optional[Union[str, UUID]] = None, value_set: Optional[str] = None) -> dict` — Gets the values of multiple variables from a variable library with a single call to list_variables.
- `get_variable_value(variable_name: str, variable_library: str | UUID, workspace: Optional[str | UUID] = None, value_set: Optional[str] = None) -> Any` — Gets the value of a single variable in a variable library.
- `_encode_b64(content: Any) -> str`
- `create_variable_library(name: str, variables: List[dict], value_sets: List[dict], value_sets_order: Optional[List[str]] = None, description: Optional[str] = None, workspace: Optional[str | UUID] = None, folder: Optional[str | PathLike] = None)` — Creates a variable library.
- `update_variable_library(variable_library: str | UUID, name: Optional[str] = None, description: Optional[str] = None, default_value_set: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates the properties of the specified variable library.
- `update_variable(variable_library: str | UUID, name: str, new_name: Optional[str] = None, type: Literal['Boolean', 'DateTime', 'Number', 'Integer', 'String'] = None, value: Optional[str] = None, note: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates the properties of the specified variable within a variable library.

### `warehouse/_items.py`
- `create_warehouse(warehouse: str, description: Optional[str] = None, case_insensitive_collation: bool = False, workspace: Optional[str | UUID] = None) -> UUID` — Creates a Fabric warehouse.
- `list_warehouses(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the warehouses within a workspace.
- `delete_warehouse(name: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a Fabric warehouse.
- `get_warehouse_tables(warehouse: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the tables in the Fabric warehouse. This function is based on INFORMATION_SCHEMA.TABLES.
- `get_warehouse_columns(warehouse: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows a list of the columns in each table within the Fabric warehouse. This function is based on INFORMATION_SCHEMA.COLU

### `warehouse/_restore_points.py`
- `list_restore_points(warehouse: str | UUID, workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns all restore points for a warehouse.
- `_resolve_restore_point_id(warehouse_id: UUID, restore_point: str | UUID, workspace_id: UUID) -> str`
- `delete_restore_point(warehouse: str | UUID, restore_point: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a restore point from a warehouse.
- `create_restore_point(warehouse: str | UUID, name: str, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Creates a restore point in a warehouse.
- `update_restore_point(warehouse: str | UUID, restore_point: str | UUID, name: Optional[str] = None, description: Optional[str] = None, workspace: Optional[str | UUID] = None)` — Updates a restore point in a warehouse.
- `restore_to_restore_point(warehouse: str | UUID, restore_point: str | UUID, workspace: Optional[str | UUID] = None)` — Restores a warehouse in-place to the restore point specified.

### `warehouse_snapshot/_items.py`
- `list_warehouse_snapshots(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Lists all warehouse snapshots for a given warehouse.
- `delete_warehouse_snapshot(warehouse_snapshot: str | UUID, workspace: Optional[str | UUID] = None)` — Deletes a warehouse snapshot in the Fabric workspace.
- `create_warehouse_snapshot(name: str, parent_warehouse: str | UUID, parent_warehouse_workspace: Optional[str | UUID] = None, warehouse_snapshot_workspace: Optional[str | UUID] = None, description: Optional[str] = None, snapshot_datetime: Optional[datetime] = None)` — Creates a Warehouse snapshot in the specified workspace.
- `update_warehouse_snapshot(warehouse_snapshot: str | UUID, name: Optional[str] = None, description: Optional[str] = None, snapshot_datetime: Optional[datetime] = None, workspace: Optional[str | UUID] = None)` — Updates the properties of a warehouse snapshot in the Fabric workspace.

### `workspace/_items.py`
- `delete_user_from_workspace(email_address: str, workspace: Optional[str | UUID] = None)` — Removes a user from a workspace.
- `update_workspace_user(email_address: str, role_name: str, principal_type: Optional[str] = 'User', workspace: Optional[str | UUID] = None)` — Updates a user's role within a workspace.
- `list_workspace_users(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — A list of all the users of a workspace and their roles.
- `add_user_to_workspace(email_address: str, role_name: str, principal_type: Optional[str] = 'User', workspace: Optional[str | UUID] = None)` — Adds a user to a workspace.
- `assign_to_capacity(capacity: str | UUID, workspace: Optional[str | UUID] = None, **kwargs)` — Assigns a workspace to a capacity.
- `unassign_from_capacity(workspace: Optional[str | UUID] = None)` — Unassigns a workspace from its assigned capacity.
- `list_role_assignments(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Shows the members of a given workspace.
- `delete_workspace(workspace: Optional[str | UUID] = None)` — Deletes a workspace.
- `get_network_communication_policy(workspace: Optional[str | UUID] = None) -> pd.DataFrame` — Returns networking communication policy for the specified workspace. This feature is currently in preview.
- `set_network_communication_policy(inbound_policy: Literal['Allow', 'Deny'], outbound_policy: Literal['Allow', 'Deny'], workspace: Optional[str | UUID] = None)` — Sets networking communication policy for the specified workspace. This API uses the PUT method and will overwrite all se
- `get_git_outbound_policy(workspace: Optional[str | UUID] = None) -> str` — Returns Git Outbound policy for the specified workspace.
- `set_git_outbound_policy(policy: Literal['Allow', 'Deny'], workspace: Optional[str | UUID] = None)` — Sets Git Outbound policy for the specified workspace, when Outbound policy is set to 'Deny'.
- `get_outbound_cloud_connection_rules(workspace: Optional[str | UUID] = None) -> dict` — Returns the cloud connection rules for the workspace enabled with Outbound Access Protection (OAP).
- `get_outbound_gateway_rules(workspace: Optional[str | UUID] = None) -> dict` — Returns the gateway rules for the workspace enabled with Outbound Access Protection (OAP).
- `set_outbound_gateway_rules(default_action: Literal['Allow', 'Deny'], allowed_gateways: List[UUID], workspace: Optional[str | UUID] = None)` — Sets the gateway rules for the workspace enabled with Outbound Access Protection (OAP).

### `workspace/_tags.py`
- `apply_workspace_tags(tags: str | List[str], workspace: Optional[str | UUID] = None)` — Apply tags to a workspace.
- `unapply_workspace_tags(tags: str | List[str], workspace: Optional[str | UUID] = None)` — Unapply tags from a workspace.