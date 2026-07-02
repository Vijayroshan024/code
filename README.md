# code
************************************************************************
* Program Name : ZSTRING_OPERATIONS_FULL_DEMO
* Purpose      : Demonstrate Basic, Intermediate and Advanced
*                String Operations in SAP ABAP
************************************************************************


************************************************************************
* Constants
************************************************************************


CONSTANTS: c_title        TYPE string VALUE 'STRING OPERATIONS IN SAP ABAP',
           c_search_word  TYPE string VALUE 'ABAP',
           c_replace_word TYPE string VALUE 'Advanced ABAP'.


************************************************************************
* Selection Screen
************************************************************************


PARAMETERS: p_name  TYPE c LENGTH 50 DEFAULT 'Harry Pattani',
            p_city  TYPE c LENGTH 30 DEFAULT 'Rajkot',
            p_text  TYPE c LENGTH 100 DEFAULT ' SAP  ABAP  Programming ABAP ',
            p_email TYPE c LENGTH 60 DEFAULT 'harry.pattani@test.com'.


************************************************************************
* Type Declarations
************************************************************************


TYPES: ty_string_tab TYPE STANDARD TABLE OF string WITH EMPTY KEY.


************************************************************************
* Data Declarations
************************************************************************


DATA: lv_name          TYPE string,
      lv_city          TYPE string,
      lv_text          TYPE string,
      lv_email         TYPE string,
      lv_full_text     TYPE string,
      lv_clean_text    TYPE string,
      lv_upper_text    TYPE string,
      lv_lower_text    TYPE string,
      lv_replaced_text TYPE string,
      lv_substring     TYPE string,
      lv_first_name    TYPE string,
      lv_last_name     TYPE string,
      lv_position      TYPE i,
      lv_length        TYPE i,
      lv_word_count    TYPE i,
      lv_count_abap    TYPE i,
      lv_reverse_text  TYPE string,
      lv_char          TYPE c LENGTH 1,
      lv_index         TYPE i,
      lv_compare_name  TYPE string,
      lt_words         TYPE ty_string_tab,
      lv_word          TYPE string.


************************************************************************
* Start of Selection
************************************************************************


START-OF-SELECTION.


************************************************************************
* Move selection-screen values to string variables
************************************************************************


lv_name  = p_name.
lv_city  = p_city.
lv_text  = p_text.
lv_email = p_email.


WRITE: / '=====================================================',
       / c_title,
       / '====================================================='.


************************************************************************
* BASIC STRING OPERATIONS
************************************************************************


WRITE: /,
       / '*********** BASIC STRING OPERATIONS ***********'.


************************************************************************
* 1. Concatenation using CONCATENATE
************************************************************************


CONCATENATE lv_name 'is from' lv_city
       INTO lv_full_text
       SEPARATED BY space.


WRITE: /,
       / '1. CONCATENATION USING CONCATENATE',
       / 'Name:', lv_name,
       / 'City:', lv_city,
       / 'Result:', lv_full_text.


************************************************************************
* 2. Concatenation using String Template
************************************************************************


lv_full_text = |{ lv_name } is currently located in { lv_city }|.


WRITE: /,
       / '2. CONCATENATION USING STRING TEMPLATE',
       / 'Result:', lv_full_text.


************************************************************************
* 3. CONDENSE - Remove extra spaces
************************************************************************


lv_clean_text = lv_text.


CONDENSE lv_clean_text.


WRITE: /,
       / '3. CONDENSE',
       / 'Original Text:', lv_text,
       / 'After CONDENSE:', lv_clean_text.


************************************************************************
* 4. String Length
************************************************************************


lv_length = strlen( lv_clean_text ).


WRITE: /,
       / '4. STRING LENGTH',
       / 'Text:', lv_clean_text,
       / 'Length:', lv_length.


************************************************************************
* 5. Uppercase and Lowercase
************************************************************************


lv_upper_text = to_upper( lv_clean_text ).
lv_lower_text = to_lower( lv_clean_text ).


WRITE: /,
       / '5. UPPERCASE AND LOWERCASE',
       / 'Uppercase:', lv_upper_text,
       / 'Lowercase:', lv_lower_text.


************************************************************************
* 6. Split Full Name
************************************************************************


SPLIT lv_name AT space INTO lv_first_name lv_last_name.


WRITE: /,
       / '6. SPLIT FULL NAME',
       / 'Full Name:', lv_name,
       / 'First Name:', lv_first_name,
       / 'Last Name:', lv_last_name.


************************************************************************
* 7. Replace First Occurrence
************************************************************************


lv_replaced_text = lv_clean_text.


REPLACE c_search_word IN lv_replaced_text WITH c_replace_word.


WRITE: /,
       / '7. REPLACE FIRST OCCURRENCE',
       / 'Before Replace:', lv_clean_text,
       / 'After Replace:', lv_replaced_text.


************************************************************************
* INTERMEDIATE STRING OPERATIONS
************************************************************************


WRITE: /,
       / '*********** INTERMEDIATE STRING OPERATIONS ***********'.


************************************************************************
* 8. Replace All Occurrences
************************************************************************


lv_replaced_text = lv_clean_text.


REPLACE ALL OCCURRENCES OF c_search_word
    IN lv_replaced_text
    WITH c_replace_word.


WRITE: /,
       / '8. REPLACE ALL OCCURRENCES',
       / 'Before Replace:', lv_clean_text,
       / 'After Replace:', lv_replaced_text.
************************************************************************
* 9. Find Word Position
************************************************************************


FIND c_search_word IN lv_clean_text MATCH OFFSET lv_position.


WRITE: /,
       / '9. FIND WORD POSITION',
       / 'Search Word:', c_search_word,
       / 'Position:', lv_position.


************************************************************************
* 10. Count Occurrences
************************************************************************


FIND ALL OCCURRENCES OF c_search_word
    IN lv_clean_text
    MATCH COUNT lv_count_abap.


WRITE: /,
       / '10. COUNT OCCURRENCES',
       / 'Search Word:', c_search_word,
       / 'Occurrences:', lv_count_abap.


************************************************************************
* 11. Substring Extraction
************************************************************************


lv_substring = lv_clean_text+0(10).


WRITE: /,
       / '11. SUBSTRING EXTRACTION',
       / 'Original Text:', lv_clean_text,
       / 'Substring:', lv_substring.


************************************************************************
* 12. Check if String Contains Word
************************************************************************


IF lv_clean_text CS c_search_word.
  WRITE: /,
         / '12. CONTAINS CHECK (CS)',
         / 'Result: Search word found.'.
ELSE.
  WRITE: /,
         / '12. CONTAINS CHECK (CS)',
         / 'Result: Search word NOT found.'.
ENDIF.


************************************************************************
* 13. Pattern Check
************************************************************************


IF lv_email CP '*@*.*'.
  WRITE: /,
         / '13. PATTERN CHECK (CP)',
         / 'Email:', lv_email,
         / 'Status: Valid Email Pattern'.
ELSE.
  WRITE: /,
         / '13. PATTERN CHECK (CP)',
         / 'Email:', lv_email,
         / 'Status: Invalid Email Pattern'.
ENDIF.
