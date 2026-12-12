# TagRelayLab Server 1.1.40

- The bundled Google provider updates its location request metadata for
  compatibility with the December 2026 Find Hub change. Device scope, FCM
  delivery, tracker identities, credentials, and EID renewal are unchanged.
- The Windows Google setup assistant now shows the current step and elapsed
  time while it prepares its dependencies.

Update using the [installation guide](INSTALLATION.md) and retain your
existing volumes. No tracker re-registration or firmware changes are needed.
Verify that an observation timestamp advances after refreshing a tracker
with a newer location in Find Hub. The provider cannot recover observations
Google does not return.

See the [Find Hub compatibility investigation](https://github.com/leonboe1/GoogleFindMyTools/issues/127)
and the [original requester-type fix by MrAvana](https://github.com/BSkando/GoogleFindMy-HA/pull/255).
