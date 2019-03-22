Field logical types determined by the constants of this enumeration:

Constant | Description
--- | ---
**FT_DOCUMENT_CLASS_CODE** | document class code
**FT_ISSUING_STATE_CODE** | issuing state code in compliance with3166-1 standard (ICAO doc 9303)
**FT_DOCUMENT_NUMBER** | document number
**FT_DATE_OF_EXPIRY** | expiry date of the document
**FT_DATE_OF_ISSUE** | issue date of the document
**FT_DATE_OF_BIRTH** | date of birth
**FT_PLACE_OF_BIRTH** | place of birth
**FT_PERSONAL_NUMBER** | personal number
**FT_SURNAME** | surname
**FT_GIVEN_NAMES** | given name(s)
**FT_MOTHERS_NAME** | mother's name
**FT_NATIONALITY** | nationality
**FT_SEX** | sex
**FT_HEIGHT** | height
**FT_WEIGHT** | weight
**FT_EYES_COLOR** | eye color
**FT_HAIR_COLOR** | hair color
**FT_ADDRESS** | address
**FT_DONOR** | organ donor indicator
**FT_SOCIAL_SECURITY_NUMBER** | social security number
**FT_DL_CLASS** | driving licence classification code
**FT_DL_ENDORSED** | driving licenсe endorsement code
**FT_DL_RESTRICTION_CODE** | driving licence restriction code
**FT_DL_UNDER_21_DATE** | date of 21st birthday
**FT_AUTHORITY** | issuing authority
**FT_SURNAME_AND_GIVEN_NAMES** | surname and given name(s)
**FT_NATIONALITY_CODE** | nationality code in compliance with ISO3166-1 standard (ICAO doc 9303)
**FT_PASSPORT_NUMBER** | passport number
**FT_INVITATION_NUMBER** | invitation number
**FT_VISA_ID** | visa identification number
**FT_VISA_CLASS** | visa class
**FT_VISA_SUB_CLASS** | visa subclass
**FT_MRZ_STRING_1** | not used
**FT_MRZ_STRING_2** | not used
**FT_MRZ_STRING_3** | not used
**FT_MRZ_TYPE** | MRZ type (ID-1 – 0, ID-2 – 1, ID-3 – 2)
**FT_OPTIONAL_DATA** | not used
**FT_DOCUMENT_CLASS_NAME** | document class name
**FT_ISSUING_STATE_NAME** | issuing state name
**FT_PLACE_OF_ISSUE** | place of issue
**FT_DOCUMENT_NUMBER_CHECKSUM** | checksum for document number
**FT_DATE_OF_BIRTH_CHECKSUM** | checksum for date of birth
**FT_DATE_OF_EXPIRY_CHECKSUM** | checksum for date of expiry
**FT_PERSONAL_NUMBER_CHECKSUM** | checksum for personal number
**FT_FINAL_CHECKSUM** | final checksum (for the whole MRZ)
**FT_PASSPORT_NUMBER_CHECKSUM** | checksum for passport number (for visas)
**FT_INVITATION_NUMBER_CHECKSUM** | checksum for invitation number (for visas)
**FT_VISA_ID_CHECKSUM** | checksum for visa identification number
**FT_SURNAME_AND_GIVEN_NAMES_CHECKSUM** | checksum for surname + given name(s)
**FT_VISA_VALID_UNTIL_CHECKSUM** | checksum for visa expiry date
**FT_OTHER** | other information
**FT_MRZ_STRINGS** | MRZ lines
**FT_NAME_SUFFIX** | name suffix
**FT_NAME_PREFIX** | name prefix
**FT_DATE_OF_ISSUE_CHECKSUM** | checksum for date of issue
**FT_DATE_OF_ISSUE_CHECK_DIGIT** |check digit for date of issue
**FT_DOCUMENT_SERIES** | document series
**FT_REG_CERT_REG_NUMBER** | serial number of registration certificate
**FT_REG_CERT_CAR_MODEL** | vehicle model
**FT_REG_CERT_CAR_COLOR** | vehicle color
**FT_REG_CERT_BODY_NUMBER** | vehicle identification number (VIN)
**FT_REG_CERT_CAR_TYPE** | vehicle type
**FT_REG_CERT_MAX_WEIGHT** | permissible maximum weight
**FT_REG_CERT_WEIGHT** | vehicle weight
**FT_ADDRESS_AREA** | address (area)
**FT_ADDRESS_STATE** | address (state)
**FT_ADDRESS_BUILDING** | address (building number)
**FT_ADDRESS_HOUSE** | address (house number)
**FT_ADDRESS_FLAT** | address (flat number)
**FT_PLACE_OF_REGISTRATION** | place of registration
**FT_DATE_OF_REGISTRATION** | date of registration
**FT_RESIDENT_FROM** | resident from (date)
**FT_RESIDENT_UNTIL** | resident until (date)
**FT_AUTHORITY_CODE** | issuing authority code (for the passport of the Russian Federation)
**FT_PLACE_OF_BIRTH_AREA** | place of birth (area)
**FT_PLACE_OF_BIRTH_STATE_CODE** | place of birth (state code)
**FT_ADDRESS_STREET** | address (street)
**FT_ADDRESS_CITY** | address (city)
**FT_ADDRESS_JURISDICTION_CODE** | address (jurisdiction code)
**FT_ADDRESS_POSTAL_CODE** | address (postal code)
**FT_DOCUMENT_NUMBER_CHECK_DIGIT** | check digit for document number
**FT_DATE_OF_BIRTH_CHECK_DIGIT** | check digit for date of birth
**FT_DATE_OF_EXPIRY_CHECK_DIGIT** | check digit for document expiry date
**FT_PERSONAL_NUMBER_CHECK_DIGIT** | check digit for personal number
**FT_FINAL_CHECK_DIGIT** | final check digit (for the whole MRZ)
**FT_PASSPORT_NUMBER_CHECK_DIGIT** | check digit for passport number (for visas)
**FT_INVITATION_NUMBER_CHECK_DIGIT** | check digit for invitation number (for visas)
**FT_VISA_ID_CHECK_DIGIT** | check digit for visa number
**FT_SURNAME_AND_GIVEN_NAMES_CHECK_DIGIT** | check digit for surname and given name(s)
**FT_VISA_VALID_UNTIL_CHECK_DIGIT** | check digit for visa expiry date
**FT_PERMIT_DL_CLASS** | permit type
**FT_PERMIT_DATE_OF_EXPIRY** | permit expiry date
**FT_PERMIT_IDENTIFIER** | permit identifier
**FT_PERMIT_DATE_OF_ISSUE** | permit issue date
**FT_PERMIT_RESTRICTION_CODE** | driving permit restriction code
**FT_PERMIT_ENDORSED** | driving permit endorsement code
**FT_ISSUE_TIMESTAMP** | a line used for document validation in accordance with the database
**FT_NUMBER_OF_DUPLICATES** | number of duplicates
**FT_MEDICAL_INDICATOR_CODES** | medical indicator/code
**FT_NON_RESIDENT_INDICATOR** | indicator showing that the document holder is a non-resident
**FT_VISA_TYPE** | visa type
**FT_VISA_VALID_FROM** | the earliest date from which the visa is valid
**FT_VISA_VALID_UNTIL** | the date until which the visa is valid
**FT_DURATION_OF_STAY** | duration of stay (in days) granted by the visa
**FT_NUMBER_OF_ENTRIES** | number of entries granted by the visa
**FT_DAY** | day in the date
**FT_MONTH** | month in the date
**FT_YEAR** | year in the date
**FT_UNIQUE_CUSTOMER_IDENTIFIER** | identification number
**FT_COMMERCIAL_VEHICLE_CODES** | commercial vehicle code
**FT_AKA_DATE_OF_BIRTH** | also known as (date of birth)
**FT_AKA_SOCIAL_SECURITY_NUMBER** | also known as (social security number)
**FT_AKA_SURNAME** | also known as (surname)
**FT_AKA_GIVEN_NAMES** | also known as (given names)
**FT_AKA_NAME_SUFFIX** | also known as (suffix name)
**FT_AKA_NAME_PREFIX** | also known as (prefix name)
**FT_MAILING_ADDRESS_STREET** | mailing address (street)
**FT_MAILING_ADDRESS_CITY** | mailing address (city)
**FT_MAILING_ADDRESS_JURISDICTION_CODE** | mailing address (jurisdiction code)
**FT_MAILING_ADDRESS_POSTAL_CODE** | mailing address (postal code)
**FT_AUDIT_INFORMATION** | a number which is used for driving licence validation
**FT_INVENTORY_NUMBER** | inventory control number
**FT_RACE_ETHNICITY** | race/ethnicity
**FT_JURISDICTION_VEHICLE_CLASS** | jurisdiction vehicle class
**FT_JURISDICTION_ENDORSEMENT_CODE** | jurisdiction endorsement code
**FT_JURISDICTION_RESTRICTION_CODE** | jurisdiction restriction code
**FT_FAMILY_NAME** | surname and (or) given name(s) at birth
**FT_GIVEN_NAMES_RUS** | given name(s) (Russian transcription)
**FT_VISA_ID_RUS** | visa ID (Russian transcription)
**FT_FATHERS_NAME** | father’s name/patronymic
**FT_FATHERS_NAME_RUS** | father’s name/patronymic (Russian transcription)
**FT_SURNAME_AND_GIVEN_NAMES_RUS** | surname and given name(s) (Russian transcription)
**FT_PLACE_OF_BIRTH_RUS** | place of birth (Russian transcription)
**FT_AUTHORITY_RUS** | document issuing authority (Russian transcription)
**FT_ISSUING_STATE_CODE_NUMERIC** | numeric issuing state code in compliance with ISO 3166-1 standard
**FT_NATIONALITY_CODE_NUMERIC** | numeric nationality code in compliance with ISO 3166-1 standard
**FT_ENGINE_POWER** | engine power
**FT_ENGINE_VOLUME** | engine capacity
**FT_CHASSIS_NUMBER** | chassis number
**FT_ENGINE_NUMBER** | engine number
**FT_ENGINE_MODEL** | engine model
**FT_VEHICLE_CATEGORY** | vehicle category
**FT_IDENTITY_CARD_NUMBER** | identity card number
**FT_CONTROL_NO** | control number
**FT_PARRENTS_GIVEN_NAMES** | parents' given names
**FT_SECOND_SURNAME** | second surname
**FT_MIDDLE_NAME** | second name
**FT_CURRENT_DATE** | reserved for internal use
**FT_FIELD_FROM_MRZ** | reserved for internal use
**FT_REG_CERT_VIN** | vehicle identification number
**FT_REG_CERT_VIN_CHECK_DIGIT** | check digit for vehicle identification number
**FT_REG_CERT_VIN_CHECKSUM** | checksum for vehicle identification number
**FT_LINE_1_CHECK_DIGIT** | check digit for the first MRZ line
**FT_LINE_2_CHECK_DIGIT** | check digit for the second MRZ line
**FT_LINE_3_CHECK_DIGIT** | check digit for the third MRZ line
**FT_LINE_1_CHECKSUM** | checksum for the first MRZ line
**FT_LINE_2_CHECKSUM** | checksum for the second MRZ line
**FT_LINE_3_CHECKSUM** | checksum for the third MRZ line
**FT_REG_CERT_REG_NUMBER_CHECK_DIGIT** | check digit for vehicle registration number
**FT_REG_CERT_REG_NUMBER_CHECKSUM** | check sum for vehicle registration number
**FT_REG_CERT_VEHICLE_ITS_CODE** | vehicle code according to ITS (IntelligentTransportation Systems ) 
**FT_CARD_ACCESS_NUMBER** | access number for RFID chip
**FT_MARITAL_STATUS** | marital status
**FT_COMPANY_NAME** | company name
**FT_SPECIAL_NOTES** | special notes
**FT_SURNAME_OF_SPOSE** | surname of spouse
**FT_TRACKING_NUMBER** | number for checking document status
**FT_BOOKLET_NUMBER** | booklet number
**FT_CHILDREN** | children
**FT_COPY** | copy number
**FT_SERIAL_NUMBER** | serial number
**FT_DOSSIER_NUMBER** | dossier number
**FT_AKA_SURNAME_AND_GIVEN_NAMES** | also known as (surname and given names)
**FT_TERRITORIAL_VALIDITY** | territorial validity
**FT_MRZ_STRINGS_WITH_CORRECT_CHECK_SUMS** | MRZ with correct checksums
**FT_DL_CDL_RESTRICTION_CODE** | commercial driving license restriction code
**FT_DL_UNDER_18_DATE** | date of 18th birthday
**FT_DL_RECORD_CREATED** | date of record creation
**FT_DL_DUPLICATE_DATE** | date of duplicate creation
**FT_DL_ISS_TYPE** | type of issued driving license
**FT_MILITARY_BOOK_NUMBER** | military card number
**FT_DESTINATION** | destination
**FT_BLOOD_GROUP** | blood group
**FT_SEQUENCE_NUMBER** | sequence number
**FT_REG_CERT_BODY_TYPE** | car body type
**FT_REG_CERT_CAR_MARK** | car make
**FT_TRANSACTION_NUMBER** | transaction number
**FT_AGE** | age
**FT_FOLIO_NUMBER** | folio number
**FT_VOTER_KEY** | voter's identification number
**FT_ADDRESS_MUNICIPALITY** | address (municipality)
**FT_ADDRESS_LOCATION** | address (location)
**FT_SECTION** | section/sector
**FT_OCR_NUMBER** | OCR number
**FT_FEDERAL_ELECTIONS** | federal elections
**FT_REFERENCE_NUMBER** | unique number
**FT_VISA_NUMBER** | visa number
**FT_VOTER** | voter
**FT_PREVIOUS_TYPE** | type/number of the previous document
**FT_STATUS_DATE_OF_EXPIRY** | status expiry date
**FT_BANKNOTE_NUMBER** | banknote number
**FT_CSC_CODE** | Customer Service Centre code
**FT_ARTISTIC_NAME** | pseudonym
**FT_ACADEMIC_TITLE** | academic title
**FT_ADDRESS_COUNTRY** | address (country)
**FT_ADDRESS_ZIPCODE** | address (zip code)
**FT_E_ID_RESIDENCE_PERMIT_1** | data on permanent residence permit 1(eID field)
**FT_E_ID_RESIDENCE_PERMIT_2** | data on permanent residence permit 2(eID field)
**FT_E_ID_PLACE_OF_BIRTH_STREET** | place of birth: street (eID field)
**FT_E_ID_PLACE_OF_BIRTH_CITY** | place of birth: city (eID field)
**FT_E_ID_PLACE_OF_BIRTH_STATE** | place of birth: state (eID field)
**FT_E_ID_PLACE_OF_BIRTH_COUNTRY** | place of birth: country (eID field)
**FT_E_ID_PLACE_OF_BIRTH_ZIPCODE** | place of birth: zip code (eID field)
**FT_CDL_CLASS** | commercial driving license class
**FT_DL_UNDER_19_DATE** | date of 19th birthday
**FT_WEIGHT_POUNDS** | weight (pounds)
**FT_LIMITED_DURATION_DOCUMENT_INDICATOR** | indicator of document limited duration
**FT_ENDORSEMENT_EXPIRATION_DATE** | endorsement expiry date
**FT_REVISION_DATE** | date of revision
**FT_COMPLIANCE_TYPE** | type of compliance
**FT_FAMILY_NAME_TRUNCATION** | family name truncation
**FT_FIRST_NAME_TRUNCATION** | first name truncation
**FT_MIDDLE_NAME_TRUNCATION** | middle name truncation
**FT_EXAM_DATE** | examination date
**FT_ORGANIZATION** | organization
**FT_DEPARTMENT** | department
**FT_PAY_GRADE** | pay grade
**FT_RANK** | rank/status/title
**FT_BENEFITS_NUMBER** | number that relates to benefit eligibility
**FT_SPONSOR_SERVICE** | sponsor's service
**FT_SPONSOR_STATUS** | sponsor's status
**FT_SPONSOR** | sponsor
**FT_RELATIONSHIP** | relationship
**FT_USCIS** | alien registration number issued by the U.S. Citizenship and Immigration Service
**FT_CATEGORY** | category
**FT_CONDITIONS** | conditions
**FT_IDENTIFIER** | identifier
**FT_CONFIGURATION** | configuration
**FT_DISCRETIONARY_DATA** | discretionary data
**FT_LINE_1_OPTIONAL_DATA** | optional data from MRZ Line 1
**FT_LINE_2_OPTIONAL_DATA** | optional data from MRZ Line 2
**FT_LINE_3_OPTIONAL_DATA** | optional data from MRZ Line 3
**FT_EQV_CODE** | equivalence value (security code)
**FT_ALT_CODE** | ALT сode
**FT_BINARY_CODE** | binary сode
**FT_PSEUDO_CODE** | pseudo-code
**FT_FEE** | fee
**FT_STAMP_NUMBER** | stamp number
**FT_GNIB_NUMBER** | registration number issued by GardaNational Immigration Bureau
**FT_DEPT_NUMBER** | department number
**FT_TELEX_CODE** | telegraph code
**FT_ALLERGIES** | allergies
**FT_SP_CODE** | Sp. code
**FT_COURT_CODE** | code of restriction imposed by court
**FT_CTY** | county code
**FT_SPONSOR_SSN** | sponsor's social security number
**FT_DO_D_NUMBER** | Department of Defense identification number
**FT_MC_NOVICE_DATE** | expiry date of Motorcycle status
**FT_DUF_NUMBER** | DUF Number (a number that is assigned to everyone who applies for residence inNorway)
**FT_AGY** | code of Philippine Land TransportationOffice Agency
**FT_PNR_CODE** | passenger name record (reservation code)
**FT_FROM_AIRPORT_CODE** | code of the airport of departure
**FT_TO_AIRPORT_CODE** | code of the airport of arrival
**FT_FLIGHT_NUMBER** | flight number
**FT_DATE_OF_FLIGHT** | date of flight
**FT_SEAT_NUMBER** | seat number
**FT_DATE_OF_ISSUE_BOARDING_PASS** | date of boarding pass issue
**FT_CCW_UNTIL** | expiration date of Concealed CarryWeapon Permit
**FT_REFERENCE_NUMBER_CHECKSUM** | checksum for reference number
**FT_REFERENCE_NUMBER_CHECK_DIGIT** | check digit for reference number
**FT_ROOM_NUMBER** | room number
**FT_RELIGION** | religion
**FT_REMAINDER_TERM** | months to expire
**FT_ELECTRONIC_TICKET_INDICATOR** | electronic ticket indicator
**FT_COMPARTMENT_CODE** | сompartment сode
**FT_CHECK_IN_SEQUENCE_NUMBER** | сheck-in sequence number on a boarding pass
**FT_AIRLINE_DESIGNATOR_OF_BOARDING_PASS_ISSUER** | code of the airline which issued the boarding pass
**FT_AIRLINE_NUMERIC_CODE** | numeric airline code
**FT_TICKET_NUMBER** | ticket number
**FT_FREQUENT_FLYER_AIRLINE_DESIGNATOR** | frequent flyer indicator
**FT_FREQUENT_FLYER_NUMBER** | frequent flyer number
**FT_FREE_BAGGAGE_ALLOWANCE** | free baggage allowance
**FT_PDF_417_CODEC** | codec for PDF417
**FT_IDENTITY_CARD_NUMBER_CHECKSUM** | checksum for identity card number
**FT_IDENTITY_CARD_NUMBER_CHECK_DIGIT** | check digit for identity card number
**FT_VETERAN** | veteran
**FT_DL_CLASS_CODE_A_1_FROM** | DL class code A1 valid from
**FT_DL_CLASS_CODE_A_1_TO** | DL class code A1 valid to
**FT_DL_CLASS_CODE_A_1_NOTES** | DL class code A1 notes
**FT_DL_CLASS_CODE_A_FROM** | DL class code A valid from
**FT_DL_CLASS_CODE_A_TO** | DL class code A valid to
**FT_DL_CLASS_CODE_A_NOTES** | DL class code A notes
**FT_DL_CLASS_CODE_B_FROM** | DL class code B valid from
**FT_DL_CLASS_CODE_B_TO** | DL class code B valid to
**FT_DL_CLASS_CODE_B_NOTES** | DL class code B notes
**FT_DL_CLASS_CODE_C_1_FROM** | DL class code C1 valid from
**FT_DL_CLASS_CODE_C_1_TO** | DL class code C1 valid to
**FT_DL_CLASS_CODE_C_1_NOTES** | DL class code C1 notes
**FT_DL_CLASS_CODE_C_FROM** | DL class code C valid from
**FT_DL_CLASS_CODE_C_TO** | DL class code C valid to
**FT_DL_CLASS_CODE_C_NOTES** | DL class code C notes
**FT_DL_CLASS_CODE_D_1_FROM** | DL class code D1 valid from
**FT_DL_CLASS_CODE_D_1_TO** | DL class code D1 valid to
**FT_DL_CLASS_CODE_D_1_NOTES** | DL class code D1 notes
**FT_DL_CLASS_CODE_D_FROM** | DL class code D valid from
**FT_DL_CLASS_CODE_D_TO** | DL class code D valid to
**FT_DL_CLASS_CODE_D_NOTES** | DL class code D notes
**FT_DL_CLASS_CODE_BE_FROM** | DL class code BE valid from
**FT_DL_CLASS_CODE_BE_TO** | DL class code BE valid to
**FT_DL_CLASS_CODE_BE_NOTES** | DL class code BE notes
**FT_DL_CLASS_CODE_C_1_E_FROM** | DL class code C1E valid from
**FT_DL_CLASS_CODE_C_1_E_TO** | DL class code C1E valid to
**FT_DL_CLASS_CODE_C_1_E_NOTES** | DL class code C1E notes
**FT_DL_CLASS_CODE_CE_FROM** | DL class code CE valid from
**FT_DL_CLASS_CODE_CE_TO** | DL class code CE valid to
**FT_DL_CLASS_CODE_CE_NOTES** | DL class code CE notes
**FT_DL_CLASS_CODE_D_1_E_FROM** | DL class code D1E valid from
**FT_DL_CLASS_CODE_D_1_E_TO** | DL class code D1E valid to
**FT_DL_CLASS_CODE_D_1_E_NOTES** | DL class code D1E notes
**FT_DL_CLASS_CODE_DE_FROM** | DL class code DE valid from
**FT_DL_CLASS_CODE_DE_TO** | DL class code DE valid to
**FT_DL_CLASS_CODE_DE_NOTES** | DL class code DE notes
**FT_DL_CLASS_CODE_M_FROM** | DL class code M valid from
**FT_DL_CLASS_CODE_M_TO** | DL class code M valid to
**FT_DL_CLASS_CODE_M_NOTES** | DL class code M notes
**FT_DL_CLASS_CODE_L_FROM** | DL class code L valid from
**FT_DL_CLASS_CODE_L_TO** | DL class code L valid to
**FT_DL_CLASS_CODE_L_NOTES** | DL class code L notes
**FT_DL_CLASS_CODE_T_FROM** | DL class code T valid from
**FT_DL_CLASS_CODE_T_TO** | DL class code T valid to
**FT_DL_CLASS_CODE_T_NOTES** | DL class code T notes
**FT_DL_CLASS_CODE_AM_FROM** | DL class code AM valid from
**FT_DL_CLASS_CODE_AM_TO** | DL class code AM valid to
**FT_DL_CLASS_CODE_AM_NOTES** | DL class code AM notes
**FT_DL_CLASS_CODE_A_2_FROM** | DL class code A2 valid from
**FT_DL_CLASS_CODE_A_2_TO** | DL class code A2 valid to
**FT_DL_CLASS_CODE_A_2_NOTES** | DL class code A2 notes
**FT_DL_CLASS_CODE_B_1_FROM** | DL class code B1 valid from
**FT_DL_CLASS_CODE_B_1_TO** | DL class code B1 valid to
**FT_DL_CLASS_CODE_B_1_NOTES** | DL class code B1 notes
**FT_SURNAME_AT_BIRTH** | surname at birth
**FT_CIVIL_STATUS** | сivil status
**FT_NUMBER_OF_SEATS** | number of seats
**FT_NUMBER_OF_STANDING_PLACES** | number of standing places
**FT_MAX_SPEED** | maximum speed
**FT_FUEL_TYPE** | fuel type
**FT_EC_ENVIRONMENTAL_TYPE** | vehicle environmental type
**FT_POWER_WEIGHT_RATIO** | power–to–weight ratio
**FT_MAX_MASS_OF_TRAILER_BRAKED** | maximum weight of the trailer without brakes
**FT_MAX_MASS_OF_TRAILER_UNBRAKED** | maximum weight of the trailer without brakes
**FT_TRANSMISSION_TYPE** | transmission type
**FT_TRAILER_HITCH** | trailer hitch
**FT_ACCOMPANIED_BY** | accompanying person
**FT_POLICE_DISTRICT** | police district
**FT_FIRST_ISSUE_DATE** | date of first issue
**FT_PAYLOAD_CAPACITY** | payload capacity
**FT_NUMBER_OF_AXELS** | number of axels
**FT_PERMISSIBLE_AXLE_LOAD** | permissible axle load
**FT_PRECINCT** | precinct
**FT_INVITED_BY** | invited by
**FT_PURPOSE_OF_ENTRY** | purpose of entry
**FT_SKIN_COLOR** | skin color
**FT_COMPLEXION** | complexion
**FT_AIRPORT_FROM** | airport of departure
**FT_AIRPORT_TO** | airport of arrival
**FT_AIRLINE_NAME** | airline name
**FT_AIRLINE_NAME_FREQUENT_FLYER** | a loyalty program offered by the airline to its customers who fly frequently
**ft_License_Number** | licenсe number
**FT_IN_TANKS** | in tanks
**ft_Exept_In_Tanks** | except in tanks
**ft_Fast_Track** | passenger using the Fast Track service in the airport
**ft_Owner** | owner
**ft_MRZ_Strings_ICAO_RFID** | MRZ strings from ICAO RFID
**ft_Number_of_Card_Issuance** | the number of times a card with this number has been issued
**ft_Number_of_Card_Issuance_Checksum** | number of card issuance checksum
**ft_Number_of_Card_Issuance_CheckDigit** | number of card issuance check digit
**ft_Century_Date_of_Birth** | century of birth
**ft_DLClassCode_A3_From** | DL class code A3 valid from
**ft_DLClassCode_A3_To** | DL class codeA3 valid to
**ft_DLClassCode_A3_Notes** | DL class code A3 notes
**ft_DLClassCode_C2_From** | DL class code C2 valid from
**ft_DLClassCode_C2_To** | DL class code C2valid to
**ft_DLClassCode_C2_Notes** | DL class code C2 notes
**ft_DLClassCode_B2_From** | DL class code B2 valid from
**ft_DLClassCode_B2_To** | DL class code B2valid to
**ft_DLClassCode_B2_Notes** | DL class code B2 notes
**ft_DLClassCode_D2_From** | DL class code D2 valid from
**ft_DLClassCode_D2_To** | DL class code D2valid to
**ft_DLClassCode_D2_Notes** | DL class code D2 notes
**ft_DLClassCode_B2E_From** | DL class code B2E valid from
**ft_DLClassCode_B2E_To** | DL class code B2E valid to
**ft_DLClassCode_B2E_Notes** | DL class code B2E notes
**ft_DLClassCode_G_From** | DL class code G valid from
**ft_DLClassCode_G_To** | DL class codeG valid to
**ft_DLClassCode_G_Notes** | DL class code G notes
**ft_DLClassCode_J_From** | DL class code J valid from
**ft_DLClassCode_J_To** | DL class codeJ valid to
**ft_DLClassCode_J_Notes** | DL class code J notes
**ft_DLClassCode_LC_From** | DL class code LC valid from
**ft_DLClassCode_LC_To** | DL class code LC valid to
**ft_DLClassCode_LC_Notes** | DL class code LC notes
**FT_BANKCARDNUMBER** | bank card number
**FT_BANKCARDVALIDTHRU** | bank card validity
**ft_TaxNumber** | tax number
**ft_HealthNumber** | health insurance number