# Gitlab to Gitea migration script.

This script uses the Gitlab and Gitea API's to migrate all data from
Gitlab to Gitea.

This script support migrating the following data:
 - Repositories & Wiki (fork status is lost)
 - Milestones
 - Labels
 - Issues (no comments)
 - Users (no profile pictures)
 - Groups
 - Public SSH keys
 - default branch commit activity

Tested with Gitlab Version 10.2.4 and Gitea Version 1.24.2.

## Usage
Change items in the config section of the script.

Install all dependencies via `python -m pip install -r requirements.txt` and
use python3 to execute the script.

### dotenv
Added `python-dotenv`, create `.env` with content as below:

```conf
GITEA_FALLBACK_GROUP_MEMBER=
REPOSITORY_MIRROR=False
GITLAB_URL=
GITLAB_TOKEN=
GITLAB_ADMIN_USER=''
GITLAB_ADMIN_PASS=''
GITEA_URL=
GITEA_TOKEN=
MIGRATE_BY_GROUPS=0
TRUNCATE_GITEA=1
GITLAB_ARCHIVE_MIGRATED_PROJECTS=0
```

### How to use with venv
To keep your local system clean, it might be helpful to store all Python dependencies in one folder.
Python provides a virtual environment package which can be used to accomplish this task.

```bash
python3 -m venv migration-env
source migration-env/bin/activate
python3 -m pip install -r requirements.txt
```

Then start the migration script `python3 migrate.py`.