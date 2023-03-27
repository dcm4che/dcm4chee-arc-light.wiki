Following body part codes can get used (based on the value of `Body Part Examined (0018,0015)` in series, if `Anatomic Region Sequence (0008,2218)` is absent) as a Code in the _eventCodeList_ of _DocumentEntry_ of Manifest KOS Document exported to XDS Repository if [XDS Exporter Properties](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Exporter-Properties#xds-exporter) 
configurations' - `DocumentEntry.includeAnatomicRegionCodes` is set to `true`.

| Body Part Examined (0018,0015) | Codes |
| --- | --- |
| [ABDOMEN](http://snomed.info/id/818981001) | `("818981001", "SCT", null, "Abdomen")` |
| [ABDOMENPELVIS](http://snomed.info/id/818982008) | `("818982008", "SCT", null, "Abdomen and Pelvis")` |
| [ABDOMINALAORTA](http://snomed.info/id/7832008) | `("7832008", "SCT", null, "Abdomen aorta")` |
| [ACJOINT](http://snomed.info/id/85856004) | `("85856004", "SCT", null, "Acromioclavicular joint")` |
| [ADRENAL](http://snomed.info/id/23451007) | `("23451007", "SCT", null, "Adrenal gland")` |
| [AMNIOTICFLUID](http://snomed.info/id/77012006) | `("77012006", "SCT", null, "Amniotic fluid")` |
| [ANKLE](http://snomed.info/id/70258002) | `("70258002", "SCT", null, "Ankle joint")` |
| [ANTECUBITALV](http://snomed.info/id/128553008) | `("128553008", "SCT", null, "Antecubital vein")` |
| [ANTCARDIACV](http://snomed.info/id/194996006) | `("194996006", "SCT", null, "Anterior cardiac vein")` |
| [ACA](http://snomed.info/id/60176003) | `("60176003", "SCT", null, "Anterior cerebral artery")` |
| [ANTCOMMA](http://snomed.info/id/8012006) | `("8012006", "SCT", null, "Anterior communicating artery")` |
| [ANTSPINALA](http://snomed.info/id/17388009) | `("17388009", "SCT", null, "Anterior spinal artery")` |
| [ANTTIBIALA](http://snomed.info/id/68053000) | `("68053000", "SCT", null, "Anterior tibial artery")` |
| [ANUSRECTUMSIGMD](http://snomed.info/id/110612005) | `("110612005", "SCT", null, "Anus, rectum and sigmoid colon")` |
| [AORTA](http://snomed.info/id/15825003) | `("15825003", "SCT", null, "Aorta")` |
| [AORTICARCH](http://snomed.info/id/57034009) | `("57034009", "SCT", null, "Aortic arch")` |
| [APPENDIX](http://snomed.info/id/66754008) | `("66754008", "SCT", null, "Appendix")` |
| [ARTERY](http://snomed.info/id/51114001) | `("51114001", "SCT", null, "Artery")` |
| [ASCAORTA](http://snomed.info/id/54247002) | `("54247002", "SCT", null, "Ascending aorta")` |
| [ASCENDINGCOLON](http://snomed.info/id/9040008) | `("9040008", "SCT", null, "Ascending colon")` |
| [AXILLA](http://snomed.info/id/91470000) | `("91470000", "SCT", null, "Axilla")` |
| [AXILLARYA](http://snomed.info/id/67937003) | `("67937003", "SCT", null, "Axillary Artery")` |
| [AXILLARYV](http://snomed.info/id/68705008) | `("68705008", "SCT", null, "Axillary vein")` |
| [AZYGOSVEIN](http://snomed.info/id/72107004) | `("72107004", "SCT", null, "Azygos vein")` |
| [BACK](http://snomed.info/id/77568009) | `("77568009", "SCT", null, "Back")` |
| [BASILARA](http://snomed.info/id/59011009) | `("59011009", "SCT", null, "Basilar artery")` |
| [BILEDUCT](http://snomed.info/id/28273000) | `("28273000", "SCT", null, "Bile Duct")` |
| [BILIARYTRACT](http://snomed.info/id/34707002) | `("34707002", "SCT", null, "Biliary tract")` |
| [BLADDER](http://snomed.info/id/89837001) | `("89837001", "SCT", null, "Bladder")` |
| [BLADDERURETHRA](http://snomed.info/id/110837003) | `("110837003", "SCT", null, "Bladder and urethra")` |
| [BRACHIALA](http://snomed.info/id/17137000) | `("17137000", "SCT", null, "Brachial artery")` |
| [BRACHIALV](http://snomed.info/id/20115005) | `("20115005", "SCT", null, "Brachial vein")` |
| [BRAIN](http://snomed.info/id/12738006) | `("12738006", "SCT", null, "Brain")` |
| [BREAST](http://snomed.info/id/76752008) | `("76752008", "SCT", null, "Breast")` |
| [BRONCHUS](http://snomed.info/id/955009) | `("955009", "SCT", null, "Bronchus")` |
| [BUTTOCK](http://snomed.info/id/46862004) | `("46862004", "SCT", null, "Buttock")` |
| [CALCANEUS](http://snomed.info/id/80144004) | `("80144004", "SCT", null, "Calcaneus")` |
| [CALF](http://snomed.info/id/53840002) | `("53840002", "SCT", null, "Calf of leg")` |
| [CAROTID](http://snomed.info/id/69105007) | `("69105007", "SCT", null, "Carotid Artery")` |
| [BULB](http://snomed.info/id/21479005) | `("21479005", "SCT", null, "Carotid Bulb")` |
| [CELIACA](http://snomed.info/id/57850000) | `("57850000", "SCT", null, "Celiac artery")` |
| [CEPHALICV](http://snomed.info/id/20699002) | `("20699002", "SCT", null, "Cephalic vein")` |
| [CEREBELLUM](http://snomed.info/id/113305005) | `("113305005", "SCT", null, "Cerebellum")` |
| [CEREBRALA](http://snomed.info/id/88556005) | `("88556005", "SCT", null, "Cerebral artery")` |
| [CEREBHEMISPHERE](http://snomed.info/id/372073000) | `("372073000", "SCT", null, "Cerebral hemisphere")` |
| [CSPINE](http://snomed.info/id/122494005) | `("122494005", "SCT", null, "Cervical spine")` |
| [CTSPINE](http://snomed.info/id/1217257000) | `("1217257000", "SCT", null, "Cervico-thoracic spine")` |
| [CERVIX](http://snomed.info/id/71252005) | `("71252005", "SCT", null, "Cervix")` |
| [CHEEK](http://snomed.info/id/60819002) | `("60819002", "SCT", null, "Cheek")` |
| [CHEST](http://snomed.info/id/43799004) | `("43799004", "SCT", null, "Chest")` |
| [CHESTABDOMEN](http://snomed.info/id/416550000) | `("416550000", "SCT", null, "Chest and Abdomen")` |
| [CHESTABDPELVIS](http://snomed.info/id/416775004) | `("416775004", "SCT", null, "Chest, Abdomen and Pelvis")` |
| [CHOROIDPLEXUS](http://snomed.info/id/80621003) | `("80621003", "SCT", null, "Choroid plexus")` |
| [CIRCLEOFWILLIS](http://snomed.info/id/11279006) | `("11279006", "SCT", null, "Circle of Willis")` |
| [CLAVICLE](http://snomed.info/id/51299004) | `("51299004", "SCT", null, "Clavicle")` |
| [COCCYX](http://snomed.info/id/64688005) | `("64688005", "SCT", null, "Coccyx")` |
| [COLON](http://snomed.info/id/71854001) | `("71854001", "SCT", null, "Colon")` |
| [COMMONBILEDUCT](http://snomed.info/id/79741001) | `("79741001", "SCT", null, "Common bile duct")` |
| [CCA](http://snomed.info/id/32062004) | `("32062004", "SCT", null, "Common carotid artery")` |
| [CFA](http://snomed.info/id/181347005) | `("181347005", "SCT", null, "Common femoral artery")` |
| [CFV](http://snomed.info/id/397363009) | `("397363009", "SCT", null, "Common femoral vein")` |
| [COMILIACA](http://snomed.info/id/73634005) | `("73634005", "SCT", null, "Common iliac artery")` |
| [COMILIACV](http://snomed.info/id/46027005) | `("46027005", "SCT", null, "Common iliac vein")` |
| [CORNEA](http://snomed.info/id/28726007) | `("28726007", "SCT", null, "Cornea")` |
| [CORONARYARTERY](http://snomed.info/id/41801008) | `("41801008", "SCT", null, "Coronary artery")` |
| [CORONARYSINUS](http://snomed.info/id/90219004) | `("90219004", "SCT", null, "Coronary sinus")` |
| [DESCAORTA](http://snomed.info/id/32672002) | `("32672002", "SCT", null, "Descending aorta")` |
| [DESCENDINGCOLON](http://snomed.info/id/32622004) | `("32622004", "SCT", null, "Descending colon")` |
| [DUODENUM](http://snomed.info/id/38848004) | `("38848004", "SCT", null, "Duodenum")` |
| [EAR](http://snomed.info/id/117590005) | `("117590005", "SCT", null, "Ear")` |
| [ELBOW](http://snomed.info/id/16953009) | `("16953009", "SCT", null, "Elbow joint")` |
| [ENDOARTERIAL](http://snomed.info/id/51114001) | `("51114001", "SCT", null, "Endo-arterial")` |
| [ENDOCARDIAC](http://snomed.info/id/80891009) | `("80891009", "SCT", null, "Endo-cardiac")` |
| [ENDOESOPHAGEAL](http://snomed.info/id/32849002) | `("32849002", "SCT", null, "Endo-esophageal")` |
| [ENDOMETRIUM](http://snomed.info/id/2739003) | `("2739003", "SCT", null, "Endometrium")` |
| [ENDONASAL](http://snomed.info/id/53342003) | `("53342003", "SCT", null, "Endo-nasal")` |
| [ENDONASOPHARYNYX](http://snomed.info/id/18962004) | `("18962004", "SCT", null, "Endo-nasopharyngeal")` |
| [ENDORECTAL](http://snomed.info/id/34402009) | `("34402009", "SCT", null, "Endo-rectal")` |
| [ENDORENAL](http://snomed.info/id/64033007) | `("64033007", "SCT", null, "Endo-renal")` |
| [ENDOURETERIC](http://snomed.info/id/87953007) | `("87953007", "SCT", null, "Endo-ureteric")` |
| [ENDOURETHRAL](http://snomed.info/id/13648007) | `("13648007", "SCT", null, "Endo-urethral")` |
| [ENDOVAGINAL](http://snomed.info/id/76784001) | `("76784001", "SCT", null, "Endo-vaginal")` |
| [ENDOVASCULAR](http://snomed.info/id/59820001) | `("59820001", "SCT", null, "Endo-vascular")` |
| [ENDOVENOUS](http://snomed.info/id/29092000) | `("29092000", "SCT", null, "Endo-venous")` |
| [ENDOVESICAL](http://snomed.info/id/48367006) | `("48367006", "SCT", null, "Endo-vesical")` |
| [WHOLEBODY](http://snomed.info/id/38266002) | `("38266002", "SCT", null, "Entire body")` |
| [EPIDIDYMIS](http://snomed.info/id/87644002) | `("87644002", "SCT", null, "Epididymis")` |
| [EPIGASTRIC](http://snomed.info/id/27947004) | `("27947004", "SCT", null, "Epigastric region")` |
| [ESOPHAGUS](http://snomed.info/id/32849002) | `("32849002", "SCT", null, "Esophagus")` |
| [EAC](http://snomed.info/id/84301002) | `("84301002", "SCT", null, "External auditory canal")` |
| [ECA](http://snomed.info/id/22286001) | `("22286001", "SCT", null, "External carotid artery")` |
| [EXTILIACA](http://snomed.info/id/113269004) | `("113269004", "SCT", null, "External iliac artery")` |
| [EXTILIACV](http://snomed.info/id/63507001) | `("63507001", "SCT", null, "External iliac vein")` |
| [EXTJUGV](http://snomed.info/id/71585003) | `("71585003", "SCT", null, "External jugular vein")` |
| [EXTREMITY](http://snomed.info/id/66019005) | `("66019005", "SCT", null, "Extremity")` |
| [EYE](http://snomed.info/id/81745001) | `("81745001", "SCT", null, "Eye")` |
| [EYELID](http://snomed.info/id/80243003) | `("80243003", "SCT", null, "Eyelid")` |
| [FACE](http://snomed.info/id/89545001) | `("89545001", "SCT", null, "Face")` |
| [FACIALA](http://snomed.info/id/23074001) | `("23074001", "SCT", null, "Facial artery")` |
| [FEMORALA](http://snomed.info/id/7657000) | `("7657000", "SCT", null, "Femoral artery")` |
| [FEMORALV](http://snomed.info/id/83419000) | `("83419000", "SCT", null, "Femoral vein")` |
| [FEMUR](http://snomed.info/id/71341001) | `("71341001", "SCT", null, "Femur")` |
| [FIBULA](http://snomed.info/id/87342007) | `("87342007", "SCT", null, "Fibula")` |
| [FINGER](http://snomed.info/id/7569003) | `("7569003", "SCT", null, "Finger")` |
| [FLANK](http://snomed.info/id/58602004) | `("58602004", "SCT", null, "Flank")` |
| [FONTANEL](http://snomed.info/id/79361005) | `("79361005", "SCT", null, "Fontanel of skull")` |
| [FOOT](http://snomed.info/id/56459004) | `("56459004", "SCT", null, "Foot")` |
| [FOREARM](http://snomed.info/id/14975008) | `("14975008", "SCT", null, "Forearm")` |
| [4THVENTRICLE](http://snomed.info/id/35918002) | `("35918002", "SCT", null, "Fourth Ventricle")` |
| [GALLBLADDER](http://snomed.info/id/28231008) | `("28231008", "SCT", null, "Gallbladder")` |
| [GASTRICV](http://snomed.info/id/110568007) | `("110568007", "SCT", null, "Gastric vein")` |
| [GENICULARA](http://snomed.info/id/128559007) | `("128559007", "SCT", null, "Genicular artery")` |
| [GESTSAC](http://snomed.info/id/300571009) | `("300571009", "SCT", null, "Gestational sac")` |
| [GLUTEAL](http://snomed.info/id/46862004) | `("46862004", "SCT", null, "Gluteal region")` |
| [GSV](http://snomed.info/id/60734001) | `("60734001", "SCT", null, "Great saphenous vein")` |
| [HAND](http://snomed.info/id/85562004) | `("85562004", "SCT", null, "Hand")` |
| [HEAD](http://snomed.info/id/69536005) | `("69536005", "SCT", null, "Head")` |
| [HEADNECK](http://snomed.info/id/774007) | `("774007", "SCT", null, "Head and Neck")` |
| [HEART](http://snomed.info/id/80891009) | `("80891009", "SCT", null, "Heart")` |
| [HEPATICA](http://snomed.info/id/76015000) | `("76015000", "SCT", null, "Hepatic artery")` |
| [HEPATICV](http://snomed.info/id/8993003) | `("8993003", "SCT", null, "Hepatic vein")` |
| [HIP](http://snomed.info/id/24136001) | `("24136001", "SCT", null, "Hip joint")` |
| [HUMERUS](http://snomed.info/id/85050009) | `("85050009", "SCT", null, "Humerus")` |
| [HYPOGASTRIC](http://snomed.info/id/11708003) | `("11708003", "SCT", null, "Hypogastric region")` |
| [HYPOPHARYNX](http://snomed.info/id/81502006) | `("81502006", "SCT", null, "Hypopharynx")` |
| [ILEUM](http://snomed.info/id/34516001) | `("34516001", "SCT", null, "Ileum")` |
| [ILIACA](http://snomed.info/id/10293006) | `("10293006", "SCT", null, "Iliac artery")` |
| [ILIACV](http://snomed.info/id/244411005) | `("244411005", "SCT", null, "Iliac vein")` |
| [ILIUM](http://snomed.info/id/22356005) | `("22356005", "SCT", null, "Ilium")` |
| [INFMESA](http://snomed.info/id/33795007) | `("33795007", "SCT", null, "Inferior mesenteric artery")` |
| [INFVENACAVA](http://snomed.info/id/64131007) | `("64131007", "SCT", null, "Inferior vena cava")` |
| [INGUINAL](http://snomed.info/id/26893007) | `("26893007", "SCT", null, "Inguinal region")` |
| [INNOMINATEA](http://snomed.info/id/12691009) | `("12691009", "SCT", null, "Innominate artery")` |
| [INNOMINATEV](http://snomed.info/id/8887007) | `("8887007", "SCT", null, "Innominate vein")` |
| [IAC](http://snomed.info/id/361078006) | `("361078006", "SCT", null, "Internal Auditory Canal")` |
| [ICA](http://snomed.info/id/86117002) | `("86117002", "SCT", null, "Internal carotid artery")` |
| [INTILIACA](http://snomed.info/id/90024005) | `("90024005", "SCT", null, "Internal iliac artery")` |
| [INTJUGULARV](http://snomed.info/id/12123001) | `("12123001", "SCT", null, "Internal jugular vein")` |
| [INTMAMMARYA](http://snomed.info/id/86117002) | `("86117002", "SCT", null, "Internal mammary artery")` |
| [INTRACRANIAL](http://snomed.info/id/1101003) | `("1101003", "SCT", null, "Intracranial")` |
| [JAW](http://snomed.info/id/661005) | `("661005", "SCT", null, "Jaw region")` |
| [JEJUNUM](http://snomed.info/id/21306003) | `("21306003", "SCT", null, "Jejunum")` |
| [JOINT](http://snomed.info/id/39352004) | `("39352004", "SCT", null, "Joint")` |
| [KIDNEY](http://snomed.info/id/64033007) | `("64033007", "SCT", null, "Kidney")` |
| [KNEE](http://snomed.info/id/72696002) | `("72696002", "SCT", null, "Knee")` |
| [LACRIMALA](http://snomed.info/id/59749000) | `("59749000", "SCT", null, "Lacrimal artery")` |
| [LARGEINTESTINE](http://snomed.info/id/14742008) | `("14742008", "SCT", null, "Large intestine")` |
| [LARYNX](http://snomed.info/id/4596009) | `("4596009", "SCT", null, "Larynx")` |
| [LATVENTRICLE](http://snomed.info/id/66720007) | `("66720007", "SCT", null, "Lateral Ventricle")` |
| [LATRIUM](http://snomed.info/id/82471001) | `("82471001", "SCT", null, "Left atrium")` |
| [LFEMORALA](http://snomed.info/id/113270003) | `("113270003", "SCT", null, "Left femoral artery")` |
| [LHEPATICV](http://snomed.info/id/273202007) | `("273202007", "SCT", null, "Left hepatic vein")` |
| [LHYPOCHONDRIAC](http://snomed.info/id/133945003) | `("133945003", "SCT", null, "Left hypochondriac region")` |
| [LINGUINAL](http://snomed.info/id/85119005) | `("85119005", "SCT", null, "Left inguinal region")` |
| [LLQ](http://snomed.info/id/68505006) | `("68505006", "SCT", null, "Left lower quadrant of abdomen")` |
| [LLUMBAR](http://snomed.info/id/1017210004) | `("1017210004", "SCT", null, "Left lumbar region")` |
| [LPORTALV](http://snomed.info/id/70253006) | `("70253006", "SCT", null, "Left portal vein")` |
| [LPULMONARYA](http://snomed.info/id/50408007) | `("50408007", "SCT", null, "Left pulmonary artery")` |
| [LUQ](http://snomed.info/id/86367003) | `("86367003", "SCT", null, "Left upper quadrant of abdomen")` |
| [LVENTRICLE](http://snomed.info/id/87878005) | `("87878005", "SCT", null, "Left ventricle")` |
| [LINGUALA](http://snomed.info/id/113264009) | `("113264009", "SCT", null, "Lingual artery")` |
| [LIVER](http://snomed.info/id/10200004) | `("10200004", "SCT", null, "Liver")` |
| [LEG](http://snomed.info/id/30021000) | `("30021000", "SCT", null, "Lower leg")` |
| [LOWERLIMB](http://snomed.info/id/61685007) | `("61685007", "SCT", null, "Lower limb")` |
| [LUMBARA](http://snomed.info/id/34635009) | `("34635009", "SCT", null, "Lumbar artery")` |
| [LUMBAR](http://snomed.info/id/52612000) | `("52612000", "SCT", null, "Lumbar region")` |
| [LSPINE](http://snomed.info/id/122496007) | `("122496007", "SCT", null, "Lumbar spine")` |
| [LSSPINE](http://snomed.info/id/1217253001) | `("1217253001", "SCT", null, "Lumbo-sacral spine")` |
| [LUMEN](http://snomed.info/id/91747007) | `("91747007", "SCT", null, "Lumen of blood vessel")` |
| [LUNG](http://snomed.info/id/39607008) | `("39607008", "SCT", null, "Lung")` |
| [MANDIBLE](http://snomed.info/id/91609006) | `("91609006", "SCT", null, "Mandible")` |
| [MASTOID](http://snomed.info/id/59066005) | `("59066005", "SCT", null, "Mastoid Bone")` |
| [MAXILLA](http://snomed.info/id/70925003) | `("70925003", "SCT", null, "Maxilla")` |
| [MEDIASTINUM](http://snomed.info/id/72410000) | `("72410000", "SCT", null, "Mediastinum")` |
| [MESENTRICA](http://snomed.info/id/86570000) | `("86570000", "SCT", null, "Mesenteric artery")` |
| [MESENTRICV](http://snomed.info/id/128583004) | `("128583004", "SCT", null, "Mesenteric vein")` |
| [MCA](http://snomed.info/id/17232002) | `("17232002", "SCT", null, "Middle cerebral artery")` |
| [MIDHEPATICV](http://snomed.info/id/273099000) | `("273099000", "SCT", null, "Middle hepatic vein")` |
| [MORISONSPOUCH](http://snomed.info/id/243977002) | `("243977002", "SCT", null, "Morisons Pouch")` |
| [MOUTH](http://snomed.info/id/123851003) | `("123851003", "SCT", null, "Mouth")` |
| [NASOPHARYNX](http://snomed.info/id/360955006) | `("360955006", "SCT", null, "Nasopharynx")` |
| [NECK](http://snomed.info/id/45048000) | `("45048000", "SCT", null, "Neck")` |
| [NECKCHEST](http://snomed.info/id/417437006) | `("417437006", "SCT", null, "Neck and Chest")` |
| [NECKCHESTABDOMEN](http://snomed.info/id/416152001) | `("416152001", "SCT", null, "Neck, Chest and Abdomen")` |
| [NECKCHESTABDPELV](http://snomed.info/id/416319003) | `("416319003", "SCT", null, "Neck, Chest, Abdomen and Pelvis")` |
| [NOSE](http://snomed.info/id/45206002) | `("45206002", "SCT", null, "Nose")` |
| [OCCPITALA](http://snomed.info/id/31145008) | `("31145008", "SCT", null, "Occipital artery")` |
| [OCCPITALV](http://snomed.info/id/32114007) | `("32114007", "SCT", null, "Occipital vein")` |
| [OPHTHALMICA](http://snomed.info/id/53549008) | `("53549008", "SCT", null, "Ophthalmic artery")` |
| [OPTICCANAL](http://snomed.info/id/55024004) | `("55024004", "SCT", null, "Optic canal")` |
| [ORBIT](http://snomed.info/id/363654007) | `("363654007", "SCT", null, "Orbital structure")` |
| [OVARY](http://snomed.info/id/15497006) | `("15497006", "SCT", null, "Ovary")` |
| [PANCREAS](http://snomed.info/id/15776009) | `("15776009", "SCT", null, "Pancreas")` |
| [PANCREATICDUCT](http://snomed.info/id/69930009) | `("69930009", "SCT", null, "Pancreatic duct")` |
| [PANCBILEDUCT](http://snomed.info/id/110621006) | `("110621006", "SCT", null, "Pancreatic duct and bile duct systems")` |
| [PARASTERNAL](http://snomed.info/id/91691001) | `("91691001", "SCT", null, "Parasternal")` |
| [PARATHYROID](http://snomed.info/id/111002) | `("111002", "SCT", null, "Parathyroid")` |
| [PAROTID](http://snomed.info/id/45289007) | `("45289007", "SCT", null, "Parotid gland")` |
| [PATELLA](http://snomed.info/id/64234005) | `("64234005", "SCT", null, "Patella")` |
| [PELVIS](http://snomed.info/id/816092008) | `("816092008", "SCT", null, "Pelvis")` |
| [PELVISLOWEXTREMT](http://snomed.info/id/1231522001) | `("1231522001", "SCT", null, "Pelvis and lower extremities")` |
| [PENILEA](http://snomed.info/id/282044005) | `("282044005", "SCT", null, "Penile artery")` |
| [PENIS](http://snomed.info/id/18911002) | `("18911002", "SCT", null, "Penis")` |
| [PERINEUM](http://snomed.info/id/38864007) | `("38864007", "SCT", null, "Perineum")` |
| [PERONEALA](http://snomed.info/id/8821006) | `("8821006", "SCT", null, "Peroneal artery")` |
| [PHANTOM](http://snomed.info/id/706342009) | `("706342009", "SCT", null, "Phantom")` |
| [PHARYNX](http://snomed.info/id/54066008) | `("54066008", "SCT", null, "Pharynx")` |
| [PHARYNXLARYNX](http://snomed.info/id/312535008) | `("312535008", "SCT", null, "Pharynx and Larynx")` |
| [PLACENTA](http://snomed.info/id/78067005) | `("78067005", "SCT", null, "Placenta")` |
| [POPLITEALA](http://snomed.info/id/43899006) | `("43899006", "SCT", null, "Popliteal artery")` |
| [POPLITEALFOSSA](http://snomed.info/id/32361000) | `("32361000", "SCT", null, "Popliteal fossa")` |
| [POPLITEALV](http://snomed.info/id/56849005) | `("56849005", "SCT", null, "Popliteal vein")` |
| [PORTALV](http://snomed.info/id/32764006) | `("32764006", "SCT", null, "Portal vein")` |
| [PCA](http://snomed.info/id/70382005) | `("70382005", "SCT", null, "Posterior cerebral artery")` |
| [POSCOMMA](http://snomed.info/id/43119007) | `("43119007", "SCT", null, "Posterior communicating artery")` |
| [POSTIBIALA](http://snomed.info/id/13363002) | `("13363002", "SCT", null, "Posterior tibial artery")` |
| [PROFFEMA](http://snomed.info/id/31677005) | `("31677005", "SCT", null, "Profunda femoris artery")` |
| [PROFFEMV](http://snomed.info/id/23438002) | `("23438002", "SCT", null, "Profunda femoris vein")` |
| [PROSTATE](http://snomed.info/id/41216001) | `("41216001", "SCT", null, "Prostate")` |
| [PULMONARYA](http://snomed.info/id/81040000) | `("81040000", "SCT", null, "Pulmonary artery")` |
| [PULMONARYV](http://snomed.info/id/122972007) | `("122972007", "SCT", null, "Pulmonary vein")` |
| [RADIALA](http://snomed.info/id/45631007) | `("45631007", "SCT", null, "Radial artery")` |
| [RADIUS](http://snomed.info/id/62413002) | `("62413002", "SCT", null, "Radius")` |
| [RADIUSULNA](http://snomed.info/id/110535000) | `("110535000", "SCT", null, "Radius and ulna")` |
| [CULDESAC](http://snomed.info/id/53843000) | `("53843000", "SCT", null, "Rectouterine pouch")` |
| [RECTUM](http://snomed.info/id/34402009) | `("34402009", "SCT", null, "Rectum")` |
| [RENALA](http://snomed.info/id/2841007) | `("2841007", "SCT", null, "Renal artery")` |
| [RENALV](http://snomed.info/id/56400007) | `("56400007", "SCT", null, "Renal vein")` |
| [RETROPERITONEUM](http://snomed.info/id/82849001) | `("82849001", "SCT", null, "Retroperitoneum")` |
| [RIB](http://snomed.info/id/113197003) | `("113197003", "SCT", null, "Rib")` |
| [RATRIUM](http://snomed.info/id/73829009) | `("73829009", "SCT", null, "Right atrium")` |
| [RFEMORALA](http://snomed.info/id/69833005) | `("69833005", "SCT", null, "Right femoral artery")` |
| [RHEPATICV](http://snomed.info/id/272998002) | `("272998002", "SCT", null, "Right hepatic vein")` |
| [RHYPOCHONDRIAC](http://snomed.info/id/133946002) | `("133946002", "SCT", null, "Right hypochondriac region")` |
| [RINGUINAL](http://snomed.info/id/37117007) | `("37117007", "SCT", null, "Right inguinal region")` |
| [RLQ](http://snomed.info/id/48544008) | `("48544008", "SCT", null, "Right lower quadrant of abdomen")` |
| [RLUMBAR](http://snomed.info/id/1017211000) | `("1017211000", "SCT", null, "Right lumbar region")` |
| [RPORTALV](http://snomed.info/id/73931004) | `("73931004", "SCT", null, "Right portal vein")` |
| [RPULMONARYA](http://snomed.info/id/78480002) | `("78480002", "SCT", null, "Right pulmonary artery")` |
| [RUQ](http://snomed.info/id/50519007) | `("50519007", "SCT", null, "Right upper quadrant of abdomen")` |
| [RVENTRICLE](http://snomed.info/id/53085002) | `("53085002", "SCT", null, "Right ventricle")` |
| [SIJOINT](http://snomed.info/id/39723000) | `("39723000", "SCT", null, "Sacroiliac joint")` |
| [SSPINE](http://snomed.info/id/54735007) | `("54735007", "SCT", null, "Sacrum")` |
| [SFJ](http://snomed.info/id/128587003) | `("128587003", "SCT", null, "Saphenofemoral junction")` |
| [SAPHENOUSV](http://snomed.info/id/362072009) | `("362072009", "SCT", null, "Saphenous vein")` |
| [SCALP](http://snomed.info/id/41695006) | `("41695006", "SCT", null, "Scalp")` |
| [SCAPULA](http://snomed.info/id/79601000) | `("79601000", "SCT", null, "Scapula")` |
| [SCLERA](http://snomed.info/id/18619003) | `("18619003", "SCT", null, "Sclera")` |
| [SCROTUM](http://snomed.info/id/20233005) | `("20233005", "SCT", null, "Scrotum")` |
| [SELLA](http://snomed.info/id/42575006) | `("42575006", "SCT", null, "Sella turcica")` |
| [SEMVESICLE](http://snomed.info/id/64739004) | `("64739004", "SCT", null, "Seminal vesicle")` |
| [SESAMOID](http://snomed.info/id/58742003) | `("58742003", "SCT", null, "Sesamoid bones of foot")` |
| [SHOULDER](http://snomed.info/id/16982005) | `("16982005", "SCT", null, "Shoulder")` |
| [SIGMOID](http://snomed.info/id/60184004) | `("60184004", "SCT", null, "Sigmoid Colon")` |
| [SKULL](http://snomed.info/id/89546000) | `("89546000", "SCT", null, "Skull")` |
| [SMALLINTESTINE](http://snomed.info/id/30315005) | `("30315005", "SCT", null, "Small Intestine")` |
| [SPINALCORD](http://snomed.info/id/2748008) | `("2748008", "SCT", null, "Spinal Cord")` |
| [SPINE](http://snomed.info/id/421060004) | `("421060004", "SCT", null, "Spine")` |
| [SPLEEN](http://snomed.info/id/78961009) | `("78961009", "SCT", null, "Spleen")` |
| [SPLENICA](http://snomed.info/id/22083002) | `("22083002", "SCT", null, "Splenic artery")` |
| [SPLENICV](http://snomed.info/id/35819009) | `("35819009", "SCT", null, "Splenic vein")` |
| [SCJOINT](http://snomed.info/id/7844006) | `("7844006", "SCT", null, "Sternoclavicular joint")` |
| [STERNUM](http://snomed.info/id/56873002) | `("56873002", "SCT", null, "Sternum")` |
| [STOMACH](http://snomed.info/id/69695003) | `("69695003", "SCT", null, "Stomach")` |
| [SUBCLAVIANA](http://snomed.info/id/36765005) | `("36765005", "SCT", null, "Subclavian artery")` |
| [SUBCLAVIANV](http://snomed.info/id/9454009) | `("9454009", "SCT", null, "Subclavian vein")` |
| [SUBCOSTAL](http://snomed.info/id/19695001) | `("19695001", "SCT", null, "Subcostal")` |
| [SUBMANDIBULAR](http://snomed.info/id/54019009) | `("54019009", "SCT", null, "Submandibular gland")` |
| [SFA](http://snomed.info/id/181349008) | `("181349008", "SCT", null, "Superficial femoral artery")` |
| [SFV](http://snomed.info/id/397364003) | `("397364003", "SCT", null, "Superficial femoral vein")` |
| [LSUPPULMONARYV](http://snomed.info/id/43863001) | `("43863001", "SCT", null, "Superior left pulmonary vein")` |
| [SMA](http://snomed.info/id/42258001) | `("42258001", "SCT", null, "Superior mesenteric artery")` |
| [RSUPPULMONARYV](http://snomed.info/id/8629005) | `("8629005", "SCT", null, "Superior right pulmonary vein")` |
| [SUPTHYROIDA](http://snomed.info/id/72021004) | `("72021004", "SCT", null, "Superior thyroid artery")` |
| [SVC](http://snomed.info/id/48345005) | `("48345005", "SCT", null, "Superior vena cava")` |
| [SUPRACLAVICULAR](http://snomed.info/id/77621008) | `("77621008", "SCT", null, "Supraclavicular region of neck")` |
| [SUPRAPUBIC](http://snomed.info/id/11708003) | `("11708003", "SCT", null, "Suprapubic region")` |
| [TMJ](http://snomed.info/id/53620006) | `("53620006", "SCT", null, "Temporomandibular joint")` |
| [TESTIS](http://snomed.info/id/40689003) | `("40689003", "SCT", null, "Testis")` |
| [THALAMUS](http://snomed.info/id/42695009) | `("42695009", "SCT", null, "Thalamus")` |
| [THIGH](http://snomed.info/id/68367000) | `("68367000", "SCT", null, "Thigh")` |
| [3RDVENTRICLE](http://snomed.info/id/49841001) | `("49841001", "SCT", null, "Third ventricle")` |
| [THORACICAORTA](http://snomed.info/id/113262008) | `("113262008", "SCT", null, "Thoracic aorta")` |
| [TSPINE](http://snomed.info/id/122495006) | `("122495006", "SCT", null, "Thoracic spine")` |
| [TLSPINE](http://snomed.info/id/1217256009) | `("1217256009", "SCT", null, "Thoraco-lumbar spine")` |
| [THORAX](http://snomed.info/id/43799004) | `("43799004", "SCT", null, "Thorax")` |
| [THUMB](http://snomed.info/id/76505004) | `("76505004", "SCT", null, "Thumb")` |
| [THYMUS](http://snomed.info/id/9875009) | `("9875009", "SCT", null, "Thymus")` |
| [THYROID](http://snomed.info/id/69748006) | `("69748006", "SCT", null, "Thyroid")` |
| [TIBIA](http://snomed.info/id/12611008) | `("12611008", "SCT", null, "Tibia")` |
| [TIBIAFIBULA](http://snomed.info/id/110536004) | `("110536004", "SCT", null, "Tibia and fibula")` |
| [TOE](http://snomed.info/id/29707007) | `("29707007", "SCT", null, "Toe")` |
| [TONGUE](http://snomed.info/id/21974007) | `("21974007", "SCT", null, "Tongue")` |
| [TRACHEA](http://snomed.info/id/44567001) | `("44567001", "SCT", null, "Trachea")` |
| [TRACHEABRONCHUS](http://snomed.info/id/110726009) | `("110726009", "SCT", null, "Trachea and bronchus")` |
| [TRANSVERSECOLON](http://snomed.info/id/485005) | `("485005", "SCT", null, "Transverse colon")` |
| [ULNA](http://snomed.info/id/23416004) | `("23416004", "SCT", null, "Ulna")` |
| [ULNARA](http://snomed.info/id/44984001) | `("44984001", "SCT", null, "Ulnar artery")` |
| [UMBILICALA](http://snomed.info/id/50536004) | `("50536004", "SCT", null, "Umbilical artery")` |
| [UMBILICAL](http://snomed.info/id/90290004) | `("90290004", "SCT", null, "Umbilical region")` |
| [UMBILICALV](http://snomed.info/id/284639000) | `("284639000", "SCT", null, "Umbilical vein")` |
| [UPPERARM](http://snomed.info/id/40983000) | `("40983000", "SCT", null, "Upper arm")` |
| [UPPERLIMB](http://snomed.info/id/53120007) | `("53120007", "SCT", null, "Upper limb")` |
| [UPRURINARYTRACT](http://snomed.info/id/431491007) | `("431491007", "SCT", null, "Upper urinary tract")` |
| [URETER](http://snomed.info/id/87953007) | `("87953007", "SCT", null, "Ureter")` |
| [URETHRA](http://snomed.info/id/13648007) | `("13648007", "SCT", null, "Urethra")` |
| [UTERUS](http://snomed.info/id/35039007) | `("35039007", "SCT", null, "Uterus")` |
| [VAGINA](http://snomed.info/id/76784001) | `("76784001", "SCT", null, "Vagina")` |
| [VEIN](http://snomed.info/id/29092000) | `("29092000", "SCT", null, "Vein")` |
| [VERTEBRALA](http://snomed.info/id/85234005) | `("85234005", "SCT", null, "Vertebral Artery")` |
| [VULVA](http://snomed.info/id/45292006) | `("45292006", "SCT", null, "Vulva")` |
| [WRIST](http://snomed.info/id/74670003) | `("74670003", "SCT", null, "Wrist joint")` |
| [ZYGOMA](http://snomed.info/id/13881006) | `("13881006", "SCT", null, "Zygoma")` |

References :
- [Correspondence of Anatomic Region Codes and Body Part Examined Defined Terms](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#chapter_L)