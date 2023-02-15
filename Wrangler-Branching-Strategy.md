Currently, there are 4 relevant branches: master, release/v2.6, v0.8, v1.0. These branches can be divided into two groups: upstream and stable.

## Upstream branches:
master and release/v2.6 can be considered "upstream" as they will contain most changes. This includes breaking changes. They are meant to correspond to rancher's branches release/v2.6 and release/v2.7 respectively. These changes get QA'd as a part of rancher. The changes in these branches are driven by asks for all dependent projects. However, the main stakeholder for these branches is the [rancher/rancher project](https://github.com/rancher/rancher).

## Stables branches:
v0.8 and v1.0 are stable branches that avoid breaking changes. They will most cherry-pick bug fixes from the upstream branches. These branches are recommended for projects that are not [rancher/rancher](https://github.com/rancher/rancher) and do not need the feature changes in the upstream branches.