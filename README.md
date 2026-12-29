# Koles templates for Unraid

Docker templates for [Koles](https://github.com/koleshq/koles), a self-hosted team chat and task tracker in one app.

| Template | What it starts |
|---|---|
| [`templates/koles-postgres.xml`](templates/koles-postgres.xml) | Postgres 17, the database of Koles. Install it first |
| [`templates/koles.xml`](templates/koles.xml) | Koles v0.5.0 (`linux/amd64`, `linux/arm64`) |

There are two because an Unraid template starts one container, and Koles needs a Postgres 17 of its own.

> **State.** The containers were started in plain Docker with the values of these templates. They have not been tested on an Unraid server yet,
> and they are not listed in Community Applications yet. Koles itself is early software (0.x).

## Add the templates

Unraid 6.10 removed the **Template repositories** field, so a repository address cannot be pasted there any more. Until Koles is listed in
Community Applications, put the files in its folder for private apps. In the Unraid terminal:

```sh
mkdir -p /boot/config/plugins/community.applications/private/koles
cd /boot/config/plugins/community.applications/private/koles
wget https://raw.githubusercontent.com/koleshq/unraid-templates/main/templates/koles-postgres.xml
wget https://raw.githubusercontent.com/koleshq/unraid-templates/main/templates/koles.xml
```

Then open the **Apps** tab and search for `koles`, or look under **Private Apps**. These copies do not update by themselves: download them again for a
new version.

This way is described by the author of Community Applications
[in the Unraid forum](https://forums.unraid.net/topic/112170-allow-template-repositories-to-be-hosted-from-other-sources/page/2/).

## Install

1. In the Unraid terminal make two secrets: `openssl rand -hex 24` for the database and `openssl rand -hex 32` for the sessions.
2. Install **koles-postgres** with the first one.
3. Install **koles**:
   - **Address** (`KOLES_PUBLIC_URL`) is the address you will open, such as `http://192.168.1.20:8247`. Sign-in works at this address only.
   - **Session secret** is the second secret.
   - **Database host** is the IP address of the server: containers on Unraid's default network do not find each other by name.
   - **Database password** is the same as in koles-postgres.
4. Open the log of `koles` and follow the setup link within an hour. It creates the administrator. For a new link restart the container.

To invite people, or to sign in on another device, fill in the SMTP values: Koles sends sign-in codes by email.

The port of the database is open to your network. To close it, put both containers on a custom Docker network, set the database host to
`koles-postgres` and its port to `5432`, and delete the port of `koles-postgres`.

Back up both folders in `appdata`. For the database use a dump (`pg_dumpall`), or stop the container before you copy its files.

## Help

[Issues of Koles](https://github.com/koleshq/koles/issues). The templates were written with AI assistance (Claude).

## License

The files in this repository are under the [MIT License](LICENSE). Koles is AGPL-3.0-only, and Postgres is under the PostgreSQL License.
