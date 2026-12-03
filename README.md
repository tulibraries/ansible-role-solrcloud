# TU Libraries SolrCloud Ansible Role

[![Build Status](https://travis-ci.com/tulibraries/ansible-role-solrcloud.svg?branch=main)](https://travis-ci.com/tulibraries/ansible-role-solrcloud)

This Ansible role installs an Apache SolrCloud cluster on Centos 7 boxes. It expects Java (tested with Java 8) is installed and a Zookeeper install is running.

## Prerequisities

To execute this role:
- Ansible 2.8.1 was used to write + test this role
- Java 8 installed on hosts
- Zookeeper (standalone or cluster) running on known IPs
- Networking is setup to allow VMs in cluster to communicate with each other

## Testing

Install the Python version specified in `.python-version`, then install
the development dependencies:

```bash
pipenv sync --dev
```

### Cache Solr binaries for local development

Molecule uses a local Solr archive to avoid downloading the binaries
for every test container.

From the repository root, download the version configured in
`solr_version`:

```bash
SOLR_VERSION="9.8.1"
mkdir -p solr-cache

curl --location --fail --retry 3 \
  --output "solr-cache/solr-${SOLR_VERSION}.tgz" \
  "https://archive.apache.org/dist/solr/solr/${SOLR_VERSION}/solr-${SOLR_VERSION}.tgz"

curl --location --fail --retry 3 \
  --output "solr-cache/solr-${SOLR_VERSION}.tgz.sha512" \
  "https://archive.apache.org/dist/solr/solr/${SOLR_VERSION}/solr-${SOLR_VERSION}.tgz.sha512"

(cd solr-cache && shasum -a 512 --check "solr-${SOLR_VERSION}.tgz.sha512")
```

Confirm that checksum verification reports `OK`.

The initial download may be slow, but the archive remains available
for subsequent local test runs. Download a new archive whenever you
change `solr_version`.

The Solr play in `molecule/default/converge.yml` selects the local archive:

```yaml
vars:
  solr_cloud_local_archive: "{{ playbook_dir }}/../../solr-cache/{{ solr_cloud_package }}"
```

Keep `/solr-cache/` in `.gitignore`. Do not commit downloaded archives.
GitHub Actions downloads and caches its own copy.

### Run Molecule

Ensure Docker is running, then execute:

```bash
pipenv run molecule test
```

## Usage

Inventory:

```
[solr]
solrcloud-stage-01 ansible_host=192.168.138.179
solrcloud-stage-02 ansible_host=192.168.156.231
solrcloud-stage-03 ansible_host=192.168.199.175
```

Then run the playbook:

```

- name: Solrcloud cluster setup
  hosts: solr
  sudo: yes
  roles:
    - role: solrcloud
```

## Variables

You need the following set in your playbook for your inventory(ies):
- zookeeper_hosts: `[zk_1_ip, zk_2_ip, zk_3_ip]` (an array of zookeeper host IPs; include ports if non-standard)
- solr_collections: `{ 'collection1': { 'shards': 1, 'replicas': 2, 'shards_per_node': 1 } }` (a dictionary of dictionaries for solrcloud collections to be created)
- solr_collections_template_path: `{{ playbook_dir }}/templates/collections/` (where the playbook can find the solr configs, in directories per collection defined above)
- solr_collections_transfer_mode: copy or synchronize - basically, copy or rsync the above collection configurations to the hosts for then loading to Zookeeper

Other Variables are defined in `defaults/main.yml`.
