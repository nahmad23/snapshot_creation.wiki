root@uxus1sitaans011:~# /usr/bin/python3 -m pip show azure-mgmt-dns
WARNING: Package(s) not found: azure-mgmt-dns
root@uxus1sitaans011:~#
root@uxus1sitaans011:~# /usr/bin/python3 -c "import azure.mgmt.dns; print(azure.mgmt.dns.__file__)"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'azure.mgmt.dns'
root@uxus1sitaans011:~# \
> ^C
root@uxus1sitaans011:~#
root@uxus1sitaans011:~# /usr/bin/python3 -m pip install --break-system-packages -r /root/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt 2>&1 | tail -60

Using cached pandas-3.0.4-cp312-cp312-manylinux_2_24_x86_64.manylinux_2_28_x86_64.whl (10.8 MB)
Using cached requests-2.34.2-py3-none-any.whl (73 kB)
Using cached aiohappyeyeballs-2.6.2-py3-none-any.whl (15 kB)
Using cached aiosignal-1.4.0-py3-none-any.whl (7.5 kB)
Using cached argcomplete-3.5.3-py3-none-any.whl (43 kB)
Using cached azure_keyvault_certificates-4.11.1-py3-none-any.whl (162 kB)
Using cached azure_keyvault_keys-4.11.1-py3-none-any.whl (200 kB)
Using cached azure_keyvault_secrets-4.11.0-py3-none-any.whl (103 kB)
Using cached azure_storage_file_datalake-12.16.0-py3-none-any.whl (255 kB)
Using cached charset_normalizer-3.4.7-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (216 kB)
Using cached cryptography-47.0.0-cp311-abi3-manylinux_2_34_x86_64.whl (4.7 MB)
Using cached frozenlist-1.8.0-cp312-cp312-manylinux1_x86_64.manylinux_2_28_x86_64.manylinux_2_5_x86_64.whl (242 kB)
Using cached humanfriendly-10.0-py2.py3-none-any.whl (86 kB)
Using cached knack-0.11.0-py3-none-any.whl (60 kB)
Using cached marshmallow-3.26.2-py3-none-any.whl (50 kB)
Using cached microsoft_kiota_abstractions-1.11.6-py3-none-any.whl (44 kB)
Using cached microsoft_kiota_authentication_azure-1.11.6-py3-none-any.whl (7.2 kB)
Using cached microsoft_kiota_http-1.11.6-py3-none-any.whl (31 kB)
Using cached microsoft_kiota_serialization_form-1.11.6-py3-none-any.whl (10 kB)
Using cached microsoft_kiota_serialization_json-1.11.6-py3-none-any.whl (11 kB)
Using cached microsoft_kiota_serialization_multipart-1.11.6-py3-none-any.whl (6.7 kB)
Using cached microsoft_kiota_serialization_text-1.11.6-py3-none-any.whl (8.9 kB)
Using cached msgraph_core-1.4.0-py3-none-any.whl (34 kB)
Using cached multidict-6.7.1-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (256 kB)
Using cached numpy-2.5.0-cp312-cp312-manylinux_2_27_x86_64.manylinux_2_28_x86_64.whl (16.7 MB)
Using cached yarl-1.24.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (105 kB)
Using cached azure_monitor_opentelemetry-1.8.8-py3-none-any.whl (41 kB)
Using cached opentelemetry_instrumentation_django-0.61b0-py3-none-any.whl (20 kB)
Using cached opentelemetry_instrumentation_fastapi-0.61b0-py3-none-any.whl (13 kB)
Using cached opentelemetry_instrumentation_flask-0.61b0-py3-none-any.whl (15 kB)
Using cached opentelemetry_instrumentation_logging-0.61b0-py3-none-any.whl (17 kB)
Using cached opentelemetry_instrumentation_psycopg2-0.61b0-py3-none-any.whl (11 kB)
Using cached opentelemetry_instrumentation_requests-0.61b0-py3-none-any.whl (14 kB)
Using cached opentelemetry_instrumentation_urllib-0.61b0-py3-none-any.whl (13 kB)
Using cached opentelemetry_instrumentation_urllib3-0.61b0-py3-none-any.whl (14 kB)
Using cached opentelemetry_sdk-1.40.0-py3-none-any.whl (141 kB)
Using cached opentelemetry_api-1.40.0-py3-none-any.whl (68 kB)
Using cached opentelemetry_instrumentation-0.61b0-py3-none-any.whl (33 kB)
Using cached opentelemetry_instrumentation_asgi-0.61b0-py3-none-any.whl (16 kB)
Using cached opentelemetry_instrumentation_dbapi-0.61b0-py3-none-any.whl (14 kB)
Using cached opentelemetry_instrumentation_wsgi-0.61b0-py3-none-any.whl (14 kB)
Using cached opentelemetry_semantic_conventions-0.61b0-py3-none-any.whl (231 kB)
Using cached opentelemetry_util_http-0.61b0-py3-none-any.whl (9.3 kB)
Using cached azure_core_tracing_opentelemetry-1.0.0b13-py3-none-any.whl (12 kB)
Using cached azure_monitor_opentelemetry_exporter-1.0.0b53-py2.py3-none-any.whl (249 kB)
Using cached cffi-2.0.0-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (219 kB)
Using cached httpx-0.28.1-py3-none-any.whl (73 kB)
Using cached httpcore-1.0.9-py3-none-any.whl (78 kB)
Using cached opentelemetry_resource_detector_azure-0.1.5-py3-none-any.whl (14 kB)
Using cached h2-4.3.0-py3-none-any.whl (61 kB)
Using cached importlib_metadata-8.7.1-py3-none-any.whl (27 kB)
Using cached anyio-4.14.1-py3-none-any.whl (124 kB)
Using cached asgiref-3.11.1-py3-none-any.whl (24 kB)
Using cached h11-0.16.0-py3-none-any.whl (37 kB)
Using cached hpack-4.2.0-py3-none-any.whl (34 kB)
Using cached hyperframe-6.1.0-py3-none-any.whl (13 kB)
Installing collected packages: packaging, opentelemetry-util-http, numpy, netaddr, multidict, importlib-metadata, hyperframe, humanfriendly, hpack, h11, frozenlist, charset_normalizer, cffi, azure-mgmt-nspkg, azure-cli-telemetry, asgiref, argcomplete, anyio, aiohappyeyeballs, yarl, requests, pandas, opentelemetry-api, marshmallow, knack, httpcore, h2, cryptography, aiosignal, oras, opentelemetry-semantic-conventions, httpx, aiohttp, opentelemetry-sdk, opentelemetry-instrumentation, msal, azure-storage-file-share, azure-storage-blob, azure-servicebus, azure-keyvault-securitydomain, azure-keyvault-secrets, azure-keyvault-keys, azure-keyvault-certificates, azure-eventhub, azure-core-tracing-opentelemetry, azure-containerregistry, azure-appconfiguration, opentelemetry-resource-detector-azure, opentelemetry-instrumentation-wsgi, opentelemetry-instrumentation-urllib3, opentelemetry-instrumentation-urllib, opentelemetry-instrumentation-requests, opentelemetry-instrumentation-logging, opentelemetry-instrumentation-dbapi, opentelemetry-instrumentation-asgi, msal-extensions, microsoft-kiota-abstractions, azure-storage-file-datalake, azure-mgmt-web, azure-mgmt-trafficmanager, azure-mgmt-sql, azure-mgmt-servicebus, azure-mgmt-search, azure-mgmt-resourcehealth, azure-mgmt-resourcegraph, azure-mgmt-redis, azure-mgmt-recoveryservicesbackup, azure-mgmt-recoveryservices, azure-mgmt-rdbms, azure-mgmt-privatedns, azure-mgmt-postgresqlflexibleservers, azure-mgmt-notificationhubs, azure-mgmt-mysqlflexibleservers, azure-mgmt-monitor, azure-mgmt-marketplaceordering, azure-mgmt-managedservices, azure-mgmt-loganalytics, azure-mgmt-keyvault, azure-mgmt-iothub, azure-mgmt-hybridcompute, azure-mgmt-hdinsight, azure-mgmt-eventhub, azure-mgmt-eventgrid, azure-mgmt-dns, azure-mgmt-devtestlabs, azure-mgmt-datafactory, azure-mgmt-cosmosdb, azure-mgmt-containerservice, azure-mgmt-containerregistry, azure-mgmt-containerinstance, azure-mgmt-cdn, azure-mgmt-batch, azure-mgmt-automation, azure-mgmt-authorization, azure-mgmt-appconfiguration, azure-mgmt-apimanagement, azure-keyvault, azure-iot-hub, opentelemetry-instrumentation-psycopg2, opentelemetry-instrumentation-flask, opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-django, microsoft-kiota-serialization-text, microsoft-kiota-serialization-multipart, microsoft-kiota-serialization-json, microsoft-kiota-serialization-form, microsoft-kiota-http, microsoft-kiota-authentication-azure, azure-cli-core, msgraph_core, azure-monitor-opentelemetry-exporter, msgraph-sdk, azure-monitor-opentelemetry, azure-ai-ml
  Attempting uninstall: packaging
    Found existing installation: packaging 24.0
ERROR: Cannot uninstall packaging 24.0, RECORD file not found. Hint: The package was installed by debian.
root@uxus1sitaans011:~#
root@uxus1sitaans011:~#
