![Torq - Banner](./docs/images/readme-banner.png)

# Torq

Torq Kubernetes CRD files are work-in-progress example template files.

Files that require custom modifications are:
 - bitcoin-core.yaml: \<rpc-auth\>
 - cluster-issuer.yaml: \<Email-Address\>
 - lnd-postgres-configmap.yaml: \<lnd-postgres-user\> and \<lnd-postgres-pass\>
 - lnd.yaml: \<RPC-Password\>, \<RPC-User\>, \<lnd-postgres-user\> and \<lnd-postgres-pass\>
 - torq-ingress.yaml: \<Public-URL\>
 - torq-postgres-configmap.yaml: \<torq-user\> and \<torq-pass\>
 - torq.yaml: \<torq-user\> and \<torq-pass\>
 - torq-export-pvc.yaml: (optional, used by torq.yaml) the storage size, it must be at least the size of your database

Torq v4.0.0 and up requires PostgreSQL 18+ with TimescaleDB 2.x. The example files use `timescale/timescaledb:latest-pg18`.

# Secret creation

`kubectl create configmap lnd-tls.cert --from-file=/path/to/lnd/tls.cert`

`kubectl create configmap lnd-admin.macaroon --from-file=/home/kobe/lnd/admin.macaroon`

# Upgrading from PostgreSQL 14

Earlier versions of these files used `timescale/timescaledb:latest-pg14` and the claim `torq-timescaledb-pv-claim`.
PostgreSQL 18 cannot use PostgreSQL 14 data, so the new files use a new claim `torq-timescaledb-pv-claim-pg18`.
The old claim is never attached to the PostgreSQL 18 database by the new files.

Steps for an existing install where Torq is already updated to v4 and shows the maintenance screen:

1. In the Torq maintenance screen, export your data and **download the file to your own computer**. An export saved in the pod is lost when the pod is replaced.
2. `kubectl scale deployment/torq-deployment --replicas=0`
3. Apply the new claim (`torq-postgres-pvc.yaml`, which creates `torq-timescaledb-pv-claim-pg18`) and the updated `torq-postgres.yaml` (PostgreSQL 18 image and the new claim). The old claim is left alone, it is your rollback.
4. `kubectl scale deployment/torq-deployment --replicas=1`, open Torq and use "Import from a previous Torq export". Then re-add your node credentials and activate the nodes.
5. Rollback: in the `torq-timescaledb-deployment` restore the old image (`latest-pg14`), the old claim name and the old `mountPath: /var/lib/postgresql/data`. Also put this line back in the data section of `torq-postgres-configmap.yaml` and apply it, otherwise PostgreSQL 14 does not find its old data (it is stored in the `pgdata` subfolder of the old volume): `PGDATA: "/var/lib/postgresql/data/pgdata"`
6. Delete the old claim only after the import is verified. Check the reclaim policy of your storage class first: with `Delete` the underlying disk is removed together with the claim.

The PostgreSQL 18 files mount the volume at `/var/lib/postgresql` and do not set `PGDATA` (like the Docker examples). PostgreSQL 18 then stores its data in `/var/lib/postgresql/18/docker` inside the volume.

# TODO

Convert more things to secrets.

## Help and feedback

Join our [Telegram group](https://t.me/joinchat/V-Dks6zjBK4xZWY0) if you need help getting started.
Feel free to ping us in the telegram group if you have any feature request or feedback.  We would also love to hear your ideas for features or any other feedback you might have.
