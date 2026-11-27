# Destination ruleset rejects a commit author email

The trigger author uses migration-fixture@blocked.invalid. Other commits use migration-fixture@allowed.example. Use a disposable destination with an active author-email rule limited to @allowed.example, no applicable bypass, and an equivalent no-ruleset control. No GitHub ruleset is created by staging this source.

This repository contains synthetic data only. It is a source fixture, not a record of a migration result.

[Documented migration limits](https://docs.github.com/en/migrations/using-github-enterprise-importer/ado/understand-migrations-from-azure-devops-to-github#limitations-on-migrated-data)
