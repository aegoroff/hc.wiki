```
prog
    : statement+ | EOF
    ;
     
statement
    :   expr NEWLINE
    | NEWLINE
    ;

expr:
    FOR 
    (
      expr_string 
    | expr_hash 
    | expr_dir 
    | expr_file 
    | expr_file_analyze
    ) 
    | expr_vardef
    ;

expr_vardef:
    LET ID ASSIGN_OP STRING
    ;

expr_string
    : STR source DO hash_clause
    ;


expr_hash:
    STR id FROM HASH source let_clause? DO brute_force_clause
    ;

expr_dir
    : FILE id FROM DIR source ( file_hash_clause | file_find_clause ) (WITHSUBS)?
    ;

file_hash_clause
    : let_clause? where_clause? DO hash_clause
    ;

file_find_clause
    : let_clause? where_clause DO FIND
    ;

expr_file
    : FILE id FROM source ( let_clause? DO hash_clause | let_clause DO VALIDATE )
    ;

expr_file_analyze
    : FILE id FROM PARAMETER where_clause DO VALIDATE
    ;

source : ID | STRING;

id : ID;

attr_clause : ID DOT attr ;

attr : str_attr | int_attr ;

hash_clause : ALG;
    
brute_force_clause
    : CRACK hash_clause
    ;

let_clause
    : LET assign (COMMA assign)*
    ;

where_clause
    : WHERE boolean_expression
    ;

boolean_expression
    : conditional_or_expression
    ;

conditional_or_expression
    : conditional_and_expression (OR conditional_and_expression)*
    ;

conditional_and_expression
    : not_expression (AND not_expression)* 
    ;

not_expression
    : exclusive_or_expression
    | NOT_OP exclusive_or_expression
    ;

exclusive_or_expression
    :    relational_expr
    |    OPEN_BRACE boolean_expression CLOSE_BRACE
    ;

relational_expr
    : ID DOT ( relational_expr_str | relational_expr_int )
    ;

relational_expr_str
    : str_attr 
    ( EQUAL STRING
    | EQUAL ID
    | NOTEQUAL STRING
    | NOTEQUAL ID
    | MATCH STRING
    | MATCH ID
    | NOTMATCH STRING
    | NOTMATCH ID
    )
    ;

relational_expr_int
    :    l=int_attr 
    (
    EQUAL INT
    | NOTEQUAL INT
    | GE INT
    | LE INT
    | LEASSIGN INT
    | GEASSIGN INT
    )
    ;

assign 
    : ID DOT ( str_attr ASSIGN_OP STRING 
    | str_attr ASSIGN_OP ID 
    | int_attr ASSIGN_OP INT )
    ;
 
str_attr
    : NAME_ATTR
    | PATH_ATTR
    | DICT_ATTR
    | ALG
    ; 

int_attr
@init
    : SIZE_ATTR
    | LIMIT_ATTR
    | OFFSET_ATTR
    | MIN_ATTR
    | MAX_ATTR
    ; 

ALG 
    : 'md2' 
    | 'md4' 
    | 'md5' 
    | 'sha1' 
    | 'sha224' 
    | 'sha256' 
    | 'sha384' 
    | 'sha512' 
    | 'crc32' 
    | 'whirlpool' 
    | 'tiger' 
    | 'tiger2' 
    | 'ripemd128' 
    | 'ripemd160' 
    | 'ripemd256' 
    | 'ripemd320' 
    | 'gost' 
    | 'snefru128' 
    | 'snefru256' 
    | 'tth' 
    | 'haval-128-3' 
    | 'haval-128-4' 
    | 'haval-128-5' 
    | 'haval-160-3' 
    | 'haval-160-4' 
    | 'haval-160-5' 
    | 'haval-192-3' 
    | 'haval-192-4' 
    | 'haval-192-5' 
    | 'haval-224-3' 
    | 'haval-224-4' 
    | 'haval-224-5' 
    | 'haval-256-3' 
    | 'haval-256-4' 
    | 'haval-256-5' 
    | 'edonr256' 
    | 'edonr512' 
    | 'ntlm' 
    | 'sha-3-224'
    | 'sha-3-256'
    | 'sha-3-384'
    | 'sha-3-512'
    | 'sha-3k-224'
    | 'sha-3k-256'
    | 'sha-3k-384'
    | 'sha-3k-512'
    ;

NAME_ATTR :    'name';

PATH_ATTR :    'path' ;

DICT_ATTR :    'dict' ;

SIZE_ATTR :    'size' ;

LIMIT_ATTR :    'limit' ;

OFFSET_ATTR : 'offset' ;

MIN_ATTR : 'min' ;

MAX_ATTR : 'max' ;

CRACK :    'crack' ;

WHERE :    'where' ;

OR: 'or' ;

AND: 'and' ;

NOT_OP: 'not' ;

FOR: 'for' ;

FROM: 'from' ;

PARAMETER: 'parameter' ;

DO: 'do' ;

FIND: 'find' ;

WITHSUBS : 'withsubs' ;
VALIDATE : 'validate' ;

LET    : 'let' ;

DIR    :    'dir' ;
FILE    :    'file' ;
HASH    :    'hash' ;
STR    :    'string' ;

fragment
STRING1 : '\'' ( options {greedy=false;} : ~('\u0027' | '\u000A' | '\u000D'))* '\'' ;

fragment
STRING2 : '"'  ( options {greedy=false;} : ~('\u0022' | '\u000A' | '\u000D'))* '"' ;

STRING : STRING1 | STRING2 ;

ID : ID_START ID_PART* ;

fragment
ID_START : '_' | 'A'..'Z' | 'a'..'z' ;

fragment
ID_PART : ID_START | '0'..'9' ;

INT :   '0'..'9'+ ;
ASSIGN_OP : ASSIGN;

NEWLINE: ';';
WS  :   (' '|'\t'| EOL )+ ;
DOT    : '.' ;
COMMA: ',' ;    
OPEN_BRACE : '(';
CLOSE_BRACE : ')';

COMMENT : ('#' | '/' '/') ~(EOL)* CR? (LF | EOF) ;

fragment
EOL : LF | CR ;

fragment
LF :    '\n' ;

fragment
CR :    '\r' ;
 
PLUS:    '+' ;

EQUAL:    ASSIGN ASSIGN ;
NOTEQUAL:    NOT ASSIGN ;

fragment
ASSIGN:    '=' ;
fragment
NOT:    '!' ;

GE:    '>' ;
LE:    '<' ;
MATCH:    '~' ;
NOTMATCH : NOT MATCH ;
LEASSIGN :LE ASSIGN;
GEASSIGN :GE ASSIGN;```