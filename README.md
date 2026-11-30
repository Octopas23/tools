This repository contains my personal notes and tools i use to bypass wafs and other security fixed.


To get all isotope domains from public programs 

curl -sk https://raw.githubusercontent.com/arkadiyt/bounty-targets-data/master/data/hackerone_data.json |jq -r '.[].targets.in_scope[] | select(.asset_type|contains("URL")) | .asset_identifier' |grep -v "*" | sort -u
