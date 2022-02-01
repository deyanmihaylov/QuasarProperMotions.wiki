# QSO data in Gaia Data Releases

## Gaia DR1

There are only a handful of quasars in Gaia DR1. A table was prepared as a result of the investigations by Mignard et. al. ([arXiv:1609.07255](https://arxiv.org/abs/1609.07255)) which contains 2191 quasars which were also used as the celestial reference frame (CRF) for Gaia DR1. This table is `gaiadr1.aux_qso_icrf2_match` and can be queried with

    SELECT * FROM gaiadr1.aux_qso_icrf2_match

There is a discrepancy between the entries in this table and the data available in the official Gaia DR1 (table `gaiadr1.gaia_source`). If we try to find the quasars from `gaiadr1.aux_qso_icrf2_match` in `gaiadr1.gaia_source` using

    SELECT * FROM gaiadr1.gaia_source dr1 INNER JOIN (SELECT * FROM gaiadr1.aux_qso_icrf2_match) dr1qso ON dr1.source_id = dr1qso.source_id

we only find 2080 quasars, i.e., there are 111 entries which are not found in the official data release. According to private communication with François Mignard, this is because the CRF sample is prepared ahead of the official release, and some of the entires that were used for the CRF were removed from the release.

These discrepancies are not too disconcerting, since there is only 1 quasar (out of the 2080) for which proper motions data is available, so any analysis is not possible and this is included here only for completeness. Below is the distribution of the 2191 quasars from `gaiadr1.aux_qso_icrf2_match` on the sky.

![](/Users/deyanmihaylov/Downloads/gaiadr1_qsos.png)

## Gaia DR2

## Gaia EDR3

## Additional data

## Production datasets
