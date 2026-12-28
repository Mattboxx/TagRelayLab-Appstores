# TagRelayLab 1.1.42

The tracker list distinguishes Google report receipt time from observation time and marks repeat deliveries. Repeated reports never refresh the location timestamp or raise confidence. No data migration or tracker re-registration required.

The Google provider now retries HTTP failures and explicit gRPC errors in response headers during EID renewal. This is not a guarantee of new sightings from the network.

See the [installation guide](INSTALLATION.md). Keep existing volumes.
