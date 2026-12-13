# concourse-nft: concourse/concourse:8.3.4 with iptables repointed to the
# nftables backend.
#
# WHY: Ubuntu 26.04 (kernel 7.0.0-48-generic) dropped the legacy netfilter
# iptables modules from the default build. On orcus only nf_tables/nft_compat
# load and /proc/net/ip_tables_names no longer exists, so any process that
# invokes the legacy `iptables` binary fails with:
#
#   iptables v1.8.13 (legacy): can't initialize iptables table `filter':
#   Table does not exist (do you need to insmod?)
#
# The Concourse worker's containerd-garden backend (via the CNI bridge
# plugin) invokes /usr/bin/iptables to build the CONCOURSE-OPERATOR chain,
# so the worker crash-looped after the OS update.
#
# Upstream fix: concourse/concourse#9449, concourse-docker PR #88 (point
# iptables/ip6tables at the nft backend in the image). That change did not
# land in the published concourse/concourse:8.3.4 image (2026-11-24).
#
# The 8.3.4 image (wolfi-based) already ships the nft backend binary
# (/usr/bin/xtables-nft-multi); only the default symlinks point at the
# legacy binary. This image adds one small layer that repoints them.
#
# The image was built by re-labelling the upstream 8.3.4 (amd64) manifest
# with this one added layer and pushed to the homelab registry as:
#
#   registry.thatsamguy.com/concourse-nft:8.3.4-nft
#
# (No Docker daemon is available in the build environment, so the layer was
# assembled by hand: original upstream layers + this symlink layer.)
#
# This Dockerfile is the declarative record of the same change for future
# rebuilds (a normal `docker build` here produces an equivalent image,
# with a gzip-compressed top layer).
FROM concourse/concourse:8.3.4

# Repoint the default iptables/ip6tables entry points (and their restore/
# save variants) at the nft backend binary already present in the image.
# -legacy and -nft suffixed names are left untouched.
RUN set -eux; \
    for d in /usr/bin /usr/sbin; do \
        for n in iptables iptables-restore iptables-save \
                 ip6tables ip6tables-restore ip6tables-save; do \
            ln -sf xtables-nft-multi "$d/$n"; \
        done; \
    done; \
    iptables --version | grep -F "nf_tables"; \
    ip6tables --version | grep -F "nf_tables"
