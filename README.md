This is a dist-git like repo for [GlusterFS](https://github.com/gluster/glusterfs).

The master brach is unused. Use an existing branch instead.
Branch names follow convention like `c<VERSION>-sig-storage-gluster-<GLUSTERFS-VERSION>` as descibed on [Naming and Patterns for Mapping Git Branches to Koji Tags](https://wiki.centos.org/BrianStinson/GitBranchesandKojiTags)

* c6-sig-storage-gluster-5: CentOS-6, glusterfs-5
* c7-sig-storage-gluster-5: CentOS-7, glusterfs-5
* c7-sig-storage-gluster-6: CentOS-7, glusterfs-6
* c8-sig-storage-gluster-7: CentOS-8, glusterfs-ld the src.rpm with:
* ...

Instructions for building the glusterfs package for the CentOS Storage SIG can be found in the following places:

* [Comunity Build System](https://wiki.centos.org/HowTos/CommunityBuildSystem)
* [Storage SIG landing page](https://wiki.centos.org/SpecialInterestGroup/Storage/Gluster)


E.g. build the src.rpm with:
    $ rpmbuild -bs \
               --define "_sourcedir $PWD/SOURCES" --define "_srcrpmdir $PWD" \
               --define "dist .el8" SPECS/glusterfs.spec
  or for C8 Stream:
    $ rpmbuild -bs \
               --define "_sourcedir $PWD/SOURCES" --define "_srcrpmdir $PWD" \
               --define "dist .el8s" SPECS/glusterfs.spec

To build:

    $ cbs build [--scratch] storage8-gluster-8-el8 glusterfs-8.5-1.el8.src.rpm
  or for C8 Stream:
    $ cbs build [--scratch] storage8s-gluster-8-el8s glusterfs-8.5-1.el8s.src.rpm


