# Analysis at subregional level

Currently country groupings are defined in `./run.R` script. Each of the region:

1. RAP
2. REU
3. RAF
4. RNE
5. GLO

Consists of subregions, meaning that we have two level hierarchy here. In the data.frame `region_key` membership in the regions is defined for each country in following manner:

| FAOST_CODE | RAF | RAF_Northern_Africa | RNE | RNE_Europe | GLO | GLO_Africa |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EGY | TRUE | TRUE | FALSE | FALSE | TRUE | TRUE |
| ITA  | FALSE | FALSE | TRUE | TRUE | TRUE | FALSE |
| USA   | FALSE | FALSE | FALSE | FALSE | TRUE | FALSE |
| CHN   | FALSE | FALSE | FALSE | FALSE | TRUE | FALSE |

The real `region_key` data.frame has 40 columns, five macro regions as in the list above and varying number of subregions. Each variable name consists of **abbreviation of the macro region** as `RAF` and the name of the subregion separated by underscore `_`, for instance `RAF_Northern_Africa`. This naming scheme allows the extraction of macroregion and subregions for particular publication.

If object `region_to_report` has value `RAF`, the function `subgrouping()` will

1. subset the columns that include `RAF` in the column names with `FAOST_CODE` column
2. create a new column `group` based on the membership of each countries in the subregions
3. return the data.frame of two columns `FAOST_CODE` and `group` as

| FAOST_CODE | group | 
| --------   | ----- |
| EGY        | Northern Africa |
| ZAF        | Southern Africa |

Based on that data we can 

1. exclude the non-African countries
2. making comparisons, aggregations at the subregional level on the fly.

This is done *automatically* or *on the fly* so if you add a new subregions or if you move country from one subregions to another, the analysis are dynamically updated

# Creating a new region with subregions

You define everything in the [`run.R`](https://github.com/UNFAOstatistics/regional15/blob/master/run.R) script starting from row ~**155**.

- You need to think of a abbreviation for your macro region like `MED` for Mediterranean countries.
- You need to list the countries based on `FAOST_CODE` that belong to subgroups:

```
MED_Northern_shore <- c(203, # Spain
                        68,  # France
                        106, # Italy
                        198, # Slovenia
                        98 # Croatia
                         )
MED_Southern_shore <- c(143, # Morocco
                        124, # Libya
                        122, # Tunisia
                        4,   # Algeria
                        59  # Egypt
                         )
```

- Then you have to specify of which subgroups `MED` group is constructed of

```
MED <- c(MED_Northern_shore,
         MED_Southhern_shore
         )
```

Once this is done, you have to add this information as a part of the `region_key` data.frame by creating dummy variables for each region/subregions that stated whether country belongs or not to that group.

```
region_key$MED                <- ifelse(region_key$FAOST_CODE %in% MED, TRUE, FALSE)
region_key$MED_Northern_shore <- ifelse(region_key$FAOST_CODE %in% MED_Northern_shore, TRUE, FALSE)
region_key$MED_Southern_shore <- ifelse(region_key$FAOST_CODE %in% MED_Southern_shore, TRUE, FALSE)
```

After defining these steps you can now rerun the script with `region_to_report` set to `MED` and get the report you like. Though, three extra steps remain, 

1. you must place
    - `front_cover_MED.pdf` and
    - `back_cover_MED.pdf` files in [`/input/templates/cover/`](https://github.com/UNFAOstatistics/regional15/tree/master/input/templates/cover)-folder
2. you must specify the dimensions for map output around line 230 in [`input/syb_main.Rnw`](https://github.com/UNFAOstatistics/regional15/blob/master/input/syb_main.Rnw)-file, and
3. you must specify the subtitle for title page around line 555 in [`input/syb_main.Rnw`](https://github.com/UNFAOstatistics/regional15/blob/master/input/syb_main.Rnw)-file

## FAOSTAT regional aggregates

| AreaCode |         AreaName        |
|----------|-------------------------|
|     5000 | World                   |
|     5100 | Africa                  |
|     5101 | Eastern Africa          |
|     5102 | Middle Africa           |
|     5103 | Northern Africa         |
|     5104 | Southern Africa         |
|     5105 | Western Africa          |
|     5200 | Americas                |
|     5203 | Northern America        |
|     5204 | Central America         |
|     5206 | Caribbean               |
|     5207 | South America           |
|     5300 | Asia                    |
|     5301 | Central Asia            |
|     5302 | Eastern Asia            |
|     5303 | Southern Asia           |
|     5304 | South-Eastern Asia      |
|     5305 | Western Asia            |
|     5400 | Europe                  |
|     5401 | Eastern Europe          |
|     5402 | Northern Europe         |
|     5403 | Southern Europe         |
|     5404 | Western Europe          |
|     5500 | Oceania                 |
|     5501 | Australia & New Zealand |
|     5502 | Melanesia               |
|     5503 | Micronesia              |
|     5504 | Polynesia               |

## syb.df regional aggregates

| FAOST_CODE |                FAO_TABLE_NAME               |                  SHORT_NAME                 |
|------------|---------------------------------------------|---------------------------------------------|
|       5000 | World                                       | World                                       |
|       5100 | Africa                                      | Africa                                      |
|       5101 | Eastern Africa                              | Eastern Africa                              |
|       5102 | Middle Africa                               | Middle Africa                               |
|       5103 | Northern Africa                             | Northern Africa                             |
|       5104 | Southern Africa                             | Southern Africa                             |
|       5105 | Western Africa                              | Western Africa                              |
|       5200 | Americas                                    | Americas                                    |
|       5203 | Northern America                            | Northern America                            |
|       5204 | Central America                             | Central America                             |
|       5205 | Latin America and the Caribbean             | Latin America and the Caribbean             |
|       5206 | Caribbean                                   | Caribbean                                   |
|       5207 | South America                               | South America                               |
|       5300 | Asia                                        | Asia                                        |
|       5301 | Central Asia                                | Central Asia                                |
|       5302 | Eastern Asia                                | Eastern Asia                                |
|       5303 | Southern Asia                               | Southern Asia                               |
|       5304 | South-Eastern Asia                          | South-Eastern Asia                          |
|       5305 | Western Asia                                | Western Asia                                |
|       5400 | Europe                                      | Europe                                      |
|       5401 | Eastern Europe                              | Eastern Europe                              |
|       5402 | Northern Europe                             | Northern Europe                             |
|       5403 | Southern Europe                             | Southern Europe                             |
|       5404 | Western Europe                              | Western Europe                              |
|       5500 | Oceania                                     | Oceania                                     |
|       5501 | Australia and New Zealand                   | Australia and New Zealand                   |
|       5502 | Melanesia                                   | Melanesia                                   |
|       5503 | Micronesia                                  | Micronesia                                  |
|       5504 | Polynesia                                   | Polynesia                                   |
|       5700 | Developed                                   | Developed                                   |
|       5800 | Developing                                  | Developing                                  |
|       5801 | Least developed countries                   | Least developed countries                   |
|       5802 | Landlocked developing countries             | Landlocked developing countries             |
|       5803 | Small island developing States              | Small island developing States              |
|       5806 | Asia excluding Japan                        | Asia excluding Japan                        |
|       5807 | Oceania excluding Australia and New Zealand | Oceania excluding Australia and New Zealand |
|       5810 | Sub-Saharan Africa                          | Sub-Saharan Africa                          |




















| 1          | Armenia        | Armenia          |
| 2          | Afghanistan    | Afghanistan      |
| 3          | Albania        | Albania          |
| 4          | Algeria        | Algeria          |
| 5          | American Samoa | "American Samoa" |
| 6          | Andorra        | Andorra          |

| 7	Angola	Angola |
| 8	Antigua and Barbuda	"Antigua and |
| Barbuda" |
| 9	Argentina	Argentina |
| 10	Australia	Australia |
| 11	Austria	Austria |
| 12	the Bahamas	Bahamas |
| 13	Bahrain	Bahrain |
| 14	Barbados	Barbados |
| 15	Belgium-Luxembourg	Belgium-Luxembourg |
| 16	Bangladesh	Bangladesh |
| 17	Bermuda	Bermuda |
| 18	Bhutan	Bhutan |
| 19	Bolivia (Plurinational State of)	Bolivia |
| 20	Botswana	Botswana |
| 21	Brazil	Brazil |
| 22	Aruba	Aruba |
| 23	Belize	Belize |
| 25	Solomon Islands	Solomon Islands |
| 26	Brunei Darussalam	Brunei Darussalam |
| 27	Bulgaria	Bulgaria |
| 28	Myanmar	Myanmar |
| 29	Burundi	Burundi |
| 32	Cameroon	Cameroon |
| 33	Canada	Canada |
| 35	Cabo Verde	Cabo Verde |
| 36	Cayman Islands	Cayman Islands |
| 37	Central African Republic	"Central African |
| Republic" |
| 38	Sri Lanka	Sri Lanka |
| 39	Chad	Chad |
| 40	Chile	Chile |
| 41	China	China mainland |
| 44	Colombia	Colombia |
| 45	the Comoros	Comoros |
| 46	Congo	Congo |
| 47	the Cook Islands	Cook Islands |
| 48	Costa Rica	Costa Rica |
| 49	Cuba	Cuba |
| 50	Cyprus	Cyprus |
| 51	Czechoslovakia	Czechoslovakia |
| 52	Azerbaijan	Azerbaijan |
| 53	Benin	Benin |
| 54	Denmark	Denmark |
| 55	Dominica	Dominica |
| 56	the Dominican Republic	Dominican Republic |
| 57	Belarus	Belarus |
| 58	Ecuador	Ecuador |
| 59	Egypt	Egypt |
| 60	El Salvador	El Salvador |
| 61	Equatorial Guinea	Equatorial Guinea |
| 62	Ethiopia PDR	Ethiopia PDR |
| 63	Estonia	Estonia |
| 64	Faroe Islands	Faroe Islands |
| 65	Falkland Islands (Malvinas)	"Falkland Islands |
| (Malvinas)" |
| 66	Fiji	Fiji |
| 67	Finland	Finland |
| 68	France	France |
| 69	French Guiana	French Guiana |
| 70	French Polynesia	French Polynesia |
| 72	Djibouti	Djibouti |
| 73	Georgia	Georgia |
| 74	Gabon	Gabon |
| 75	the Gambia	Gambia |
| 79	Germany	Germany |
| 80	Bosnia and Herzegovina	"Bosnia and |
| Herzegovina" |
| 81	Ghana	Ghana |
| 82	Gibraltar	Gibraltar |
| 83	Kiribati	Kiribati |
| 84	Greece	Greece |
| 85	Greenland	Greenland |
| 86	Grenada	Grenada |
| 87	Guadeloupe	Guadeloupe |
| 88	Guam	Guam |
| 89	Guatemala	Guatemala |
| 90	Guinea	Guinea |
| 91	Guyana	Guyana |
| 93	Haiti	Haiti |
| 94	Holy See	Holy See |
| 95	Honduras	Honduras |
| 96	China, Hong Kong SAR	Hong Kong |
| 97	Hungary	Hungary |
| 98	Croatia	Croatia |
| 99	Iceland	Iceland |
| 100	India	India |
| 101	Indonesia	Indonesia |
| 102	Iran (Islamic Republic of)	"Iran |
| (Islamic Republic of)" |
| 103	Iraq	Iraq |
| 104	Ireland	Ireland |
| 105	Israel	Israel |
| 106	Italy	Italy |
| 107	Côte d'Ivoire	Côte d'Ivoire |
| 108	Kazakhstan	Kazakhstan |
| 109	Jamaica	Jamaica |
| 110	Japan	Japan |
| 112	Jordan	Jordan |
| 113	Kyrgyzstan	Kyrgyzstan |
| 114	Kenya	Kenya |
| 115	Cambodia	Cambodia |
| 116	Democratic People's Republic of Korea	North Korea |
| 117	Republic of Korea	Republic of Korea |
| 118	Kuwait	Kuwait |
| 119	Latvia	Latvia |
| 120	the Lao People's Democratic Republic	Laos |
| 121	Lebanon	Lebanon |
| 122	Lesotho	Lesotho |
| 123	Liberia	Liberia |
| 124	Libya	Libya |
| 125	Liechtenstein	Liechtenstein |
| 126	Lithuania	Lithuania |
| 127	the Marshall Islands	Marshall Islands |
| 128	China, Macao SAR	Macao |
| 129	Madagascar	Madagascar |
| 130	Malawi	Malawi |
| 131	Malaysia	Malaysia |
| 132	Maldives	Maldives |
| 133	Mali	Mali |
| 134	Malta	Malta |
| 135	Martinique	Martinique |
| 136	Mauritania	Mauritania |
| 137	Mauritius	Mauritius |
| 138	Mexico	Mexico |
| 140	Monaco	Monaco |
| 141	Mongolia	Mongolia |
| 142	Montserrat	Montserrat |
| 143	Morocco	Morocco |
| 144	Mozambique	Mozambique |
| 145	Micronesia (Federated States of)	Micronesia |
| 146	Republic of Moldova	"Republic of |
| Moldova" |
| 147	Namibia	Namibia |
| 148	Nauru	Nauru |
| 149	Nepal	Nepal |
| 150	the Netherlands	Netherlands |
| 151	Netherlands Antilles	"Netherlands |
| Antilles" |
| 153	New Caledonia	New Caledonia |
| 154	The former Yugoslav Republic of Macedonia	Macedonia |
| 155	Vanuatu	Vanuatu |
| 156	New Zealand	New Zealand |
| 157	Nicaragua	Nicaragua |
| 158	the Niger	Niger |
| 159	Nigeria	Nigeria |
| 160	Niue	Niue |
| 161	Norfolk Island	Norfolk Island |
| 162	Norway	Norway |
| 163	Northern Mariana Islands	"N. Mariana |
| Islands" |
| 164	Pacific Islands, Trust Territory of	Pacific Islands |
| 165	Pakistan	Pakistan |
| 166	Panama	Panama |
| 167	the Czech Republic	Czech Republic |
| 168	Papua New Guinea	"Papua New |
| Guinea" |
| 169	Paraguay	Paraguay |
| 170	Peru	Peru |
| 171	the Philippines	Philippines |
| 172	Pitcairn Islands	Pitcairn Islands |
| 173	Poland	Poland |
| 174	Portugal	Portugal |
| 175	Guinea-Bissau	Guinea-Bissau |
| 176	Timor-Leste	Timor-Leste |
| 177	Puerto Rico	Puerto Rico |
| 178	Eritrea	Eritrea |
| 179	Qatar	Qatar |
| 180	Palau	Palau |
| 181	Zimbabwe	Zimbabwe |
| 182	Réunion	RÃ©union |
| 183	Romania	Romania |
| 184	Rwanda	Rwanda |
| 185	the Russian Federation	Russian Federation |
| 186	Serbia and Montenegro	"Serbia and |
| Montenegro" |
| 187	Saint Helena, Ascension and Tristan da Cunha	Saint Helena |
| 188	Saint Kitts and Nevis	"Saint Kitts |
| and Nevis" |
| 189	Saint Lucia	Saint Lucia |
| 190	Saint Pierre and Miquelon	"Saint Pierre |
| and Miquelon" |
| 191	Saint Vincent and the Grenadines	"Saint Vincent |
| and the |
| Grenadines" |
| 192	San Marino	San Marino |
| 193	Sao Tome and Principe	"Sao Tome and |
| Principe" |
| 194	Saudi Arabia	Saudi Arabia |
| 195	Senegal	Senegal |
| 196	Seychelles	Seychelles |
| 197	Sierra Leone	Sierra Leone |
| 198	Slovenia	Slovenia |
| 199	Slovakia	Slovakia |
| 200	Singapore	Singapore |
| 201	Somalia	Somalia |
| 202	South Africa	South Africa |
| 203	Spain	Spain |
| 206	the Sudan	Sudan |
| 207	Suriname	Suriname |
| 208	Tajikistan	Tajikistan |
| 209	Swaziland	Swaziland |
| 210	Sweden	Sweden |
| 211	Switzerland	Switzerland |
| 212	the Syrian Arab Republic	Syria |
| 213	Turkmenistan	Turkmenistan |
| 214	Taiwan, Province of China	Taiwan |
| 215	the United Republic of Tanzania	Tanzania |
| 216	Thailand	Thailand |
| 217	Togo	Togo |
| 218	Tokelau	Tokelau |
| 219	Tonga	Tonga |
| 220	Trinidad and Tobago	"Trinidad and |
| Tobago" |
| 221	Oman	Oman |
| 222	Tunisia	Tunisia |
| 223	Turkey	Turkey |
| 224	Turks and Caicos Islands	"Turks and |
| Caicos Is." |
| 225	the United Arab Emirates	"United Arab |
| Emirates" |
| 226	Uganda	Uganda |
| 227	Tuvalu	Tuvalu |
| 228	Union of Soviet Socialist Republic	Soviet Union |
| 229	the United Kingdom of Great Britain and Northern Ireland	United Kingdom |
| 230	Ukraine	Ukraine |
| 231	the United States of America	"United States |
| of America" |
| 233	Burkina Faso	Burkina Faso |
| 234	Uruguay	Uruguay |
| 235	Uzbekistan	Uzbekistan |
| 236	Venezuela (Bolivarian Republic of)	Venezuela |
| 237	Viet Nam	Viet Nam |
| 238	Ethiopia	Ethiopia |
| 239	British Virgin Islands	British Virgin Islands |
| 240	United States Virgin Islands	U.S. Virgin Islands |
| 243	Wallis and Futuna Islands	"Wallis and |
| Futuna Is." |
| 244	Samoa	Samoa |
| 248	Yugoslav SFR	Yugoslav SFR |
| 249	Yemen	Yemen |
| 250	the Democratic Republic of the Congo	DR Congo |
| 251	Zambia	Zambia |
| 255	Belgium	Belgium |
| 256	Luxembourg	Luxembourg |
| 258	Anguilla	Anguilla |
| 259	Channel Islands	Channel Islands |
| 260	Svalbard and Jan Mayen Islands	Svalbard |
| 264	Isle of Man	Isle of Man |
| 270	Mayotte	Mayotte |
| 272	Serbia	Serbia |
| 273	Montenegro	Montenegro |
| 276	the Sudan	Sudan |
| 277	South Sudan	South Sudan |
| 278	Bonaire, Sint Eustatius and Saba	Bonaire, Sint Eustatius and Saba |
| 279	Curaçao	CuraÃ§ao |
| 280	Sint Maarten (Dutch Part)	Sint Maarten (Dutch Part) |
| 281	Saint-Martin (French Part)	Saint-Martin (French Part) |
| 283	Jersey	Jersey |
| 299	West Bank and Gaza Strip	"Occupied |
| Palestinian Territory" |
| 348	Latin America	Latin America |
| 351	China	China |
| 357	China	China mainland and Taiwan |
| 5000	World	World |
| 5100	Africa	Africa |
| 5101	Eastern Africa	Eastern Africa |
| 5102	Middle Africa	Middle Africa |
| 5103	Northern Africa	Northern Africa |
| 5104	Southern Africa	Southern Africa |
| 5105	Western Africa	Western Africa |
| 5200	Americas	Americas |
| 5203	Northern America	Northern America |
| 5204	Central America	Central America |
| 5205	Latin America and the Caribbean	Latin America and the Caribbean |
| 5206	Caribbean	Caribbean |
| 5207	South America	South America |
| 5300	Asia	Asia |
| 5301	Central Asia	Central Asia |
| 5302	Eastern Asia	Eastern Asia |
| 5303	Southern Asia	Southern Asia |
| 5304	South-Eastern Asia	South-Eastern Asia |
| 5305	Western Asia	Western Asia |
| 5400	Europe	Europe |
| 5401	Eastern Europe	Eastern Europe |
| 5402	Northern Europe	Northern Europe |
| 5403	Southern Europe	Southern Europe |
| 5404	Western Europe	Western Europe |
| 5500	Oceania	Oceania |
| 5501	Australia and New Zealand	Australia and New Zealand |
| 5502	Melanesia	Melanesia |
| 5503	Micronesia	Micronesia |
| 5504	Polynesia	Polynesia |
| 5700	Developed	Developed |
| 5800	Developing	Developing |
| 5801	Least developed countries	Least developed countries |
| 5802	Landlocked developing countries	Landlocked developing countries |
| 5803	Small island developing States	Small island developing States |
| 5806	Asia excluding Japan	Asia excluding Japan |
| 5807	Oceania excluding Australia and New Zealand	Oceania excluding Australia and New Zealand |
| 5810	Sub-Saharan Africa	Sub-Saharan Africa |