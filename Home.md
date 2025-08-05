**Welcome to the EMC MOM6 wiki!**

This is the [EMC](https://www.emc.ncep.noaa.gov/emc.php) fork of the [Modular Ocean Model version 6 (MOM6).](https://github.com/mom-ocean/MOM6)

## Branches:
1. `dev/emc` branch is akin to the _main_ branch and follows the `main` branch of [mom-ocean/MOM6.](https://github.com/mom-ocean/MOM6)
   It is the default branch. Updates to this are coordinated with the following:
   - [UFS community.](https://github.com/ufs-community/ufs-weather-model/blob/develop/MOM6-interface/mom6_files.cmake)
   - [HAFS community.](https://github.com/hafs-community/ufs-weather-model/blob/3cbd332b7d951fa0255907a7624e112d1b4dadb6/MOM6-interface/mom6_files.cmake) 
   - [SOCA.](https://github.com/NOAA-EMC/soca/blob/288056cdf3dd5fe1c58d0f9ae68796aa7c1237b7/external/mom6/mom6_files.cmake)

   **Note**: Due to these connections, updates (i.e., PRs) to this branch take a _while_; they need to be coordinated across communities.
2. `emc_work` branch is EMC's _developmental_ branch. Whose purpose is to:
   - Collect all the updates from/within the EMC.
   - Coordinate these updates with the [MOM6 consortium](https://mom6.readthedocs.io/en/main/api/generated/pages/Testing.html#consortium-testing) via a PR to the `main` branch of [mom-ocean/MOM6.](https://github.com/mom-ocean/MOM6)
   - Once this branch (i.e., `emc_work`) gets updated
     - `dev/emc` branch gets updated via a PR that is coordinated with the [UFS community.](https://github.com/ufs-community/ufs-weather-model/)
     - Then these two branches get synced.
    
### Remarks:
- See [MOM6 documentation posted here.](https://mom6.readthedocs.io/en/main/index.html)
- The [MOM6-examples wiki](https://github.com/NOAA-GFDL/MOM6-examples/wiki) is also a great resource.