# ResearchHub ER Diagram and Schema Diagram

## ER Diagram

```mermaid
erDiagram
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ SAVED_PAPERS : saves
    USERS ||--o{ SEARCH_HISTORY : performs
    USERS ||--o{ FOLLOWED_AUTHORS : follows
    USERS ||--o{ USER_ACTIVITY : generates
    USERS ||--o{ AUDIT_LOGS : creates

    JOURNALS ||--o{ RESEARCH_PAPERS : publishes

    RESEARCH_PAPERS ||--o{ REVIEWS : receives
    RESEARCH_PAPERS ||--o{ SAVED_PAPERS : saved_as
    RESEARCH_PAPERS ||--o{ USER_ACTIVITY : receives_activity
    RESEARCH_PAPERS ||--o{ PAPER_AUTHORS : has_authors
    RESEARCH_PAPERS ||--o{ PAPER_FIELDS : categorized_as
    RESEARCH_PAPERS ||--o{ PAPER_KEYWORDS : tagged_with
    RESEARCH_PAPERS ||--o{ CITATIONS : citing_paper
    RESEARCH_PAPERS ||--o{ CITATIONS : cited_paper

    AUTHORS ||--o{ PAPER_AUTHORS : writes
    AUTHORS ||--o{ FOLLOWED_AUTHORS : followed_by

    RESEARCH_FIELDS ||--o{ PAPER_FIELDS : contains
    RESEARCH_FIELDS ||--o{ RESEARCH_FIELDS : parent_of

    KEYWORDS ||--o{ PAPER_KEYWORDS : tags

    USERS {
        int user_id PK
        string username UK
        string email UK
        string password_hash
        string full_name
        string role
        string affiliation
        string country
        string profile_picture_url
        text bio
        boolean is_active
        datetime last_login
        datetime created_at
        datetime updated_at
    }

    AUTHORS {
        int author_id PK
        string full_name
        string affiliation
        string country
        string email
        int h_index
        text biography
        string researcher_url
        string orcid UK
        datetime created_at
        datetime updated_at
    }

    JOURNALS {
        int journal_id PK
        string name UK
        string issn UK
        string publisher
        decimal impact_factor
        int h_index
        string website
        text description
        datetime created_at
        datetime updated_at
    }

    RESEARCH_PAPERS {
        int paper_id PK
        int journal_id FK
        string title
        longtext abstract
        string doi UK
        date publication_date
        int volume
        int issue
        string pages
        int citation_count
        int view_count
        int download_count
        string pdf_url
        string language
        boolean is_peer_reviewed
        datetime created_at
        datetime updated_at
    }

    RESEARCH_FIELDS {
        int field_id PK
        string field_name UK
        text description
        int parent_field_id FK
        datetime created_at
    }

    KEYWORDS {
        int keyword_id PK
        string keyword UK
        int frequency
        datetime created_at
    }

    REVIEWS {
        int review_id PK
        int user_id FK
        int paper_id FK
        int rating
        text review_text
        boolean is_helpful
        datetime created_at
        datetime updated_at
    }

    SAVED_PAPERS {
        int saved_id PK
        int user_id FK
        int paper_id FK
        string collection_name
        datetime saved_at
    }

    FOLLOWED_AUTHORS {
        int follow_id PK
        int user_id FK
        int author_id FK
        datetime followed_at
    }

    PAPER_AUTHORS {
        int paper_id PK,FK
        int author_id PK,FK
        int author_order
    }

    PAPER_FIELDS {
        int paper_id PK,FK
        int field_id PK,FK
        decimal relevance_score
    }

    PAPER_KEYWORDS {
        int paper_id PK,FK
        int keyword_id PK,FK
    }

    CITATIONS {
        int citation_id PK
        int citing_paper_id FK
        int cited_paper_id FK
        text context
    }

    SEARCH_HISTORY {
        int search_id PK
        int user_id FK
        string search_query
        json filters_applied
        int results_count
        string search_type
        datetime searched_at
    }

    AUDIT_LOGS {
        int log_id PK
        int user_id FK
        enum action
        string table_name
        int record_id
        json old_values
        json new_values
        datetime action_timestamp
    }

    USER_ACTIVITY {
        int activity_id PK
        int user_id FK
        enum activity_type
        int paper_id FK
        datetime activity_timestamp
    }
```

## Schema Diagram

```mermaid
flowchart LR
    subgraph Identity
        USERS["USERS<br/>PK user_id<br/>UK username<br/>UK email<br/>password_hash<br/>full_name<br/>role<br/>affiliation<br/>country<br/>profile_picture_url<br/>bio<br/>is_active<br/>last_login<br/>created_at<br/>updated_at"]
    end

    subgraph Research_Catalog["Research catalog"]
        JOURNALS["JOURNALS<br/>PK journal_id<br/>UK name<br/>UK issn<br/>publisher<br/>impact_factor<br/>h_index<br/>website<br/>description<br/>created_at<br/>updated_at"]
        RESEARCH_PAPERS["RESEARCH_PAPERS<br/>PK paper_id<br/>FK journal_id<br/>title<br/>abstract<br/>UK doi<br/>publication_date<br/>volume<br/>issue<br/>pages<br/>citation_count<br/>view_count<br/>download_count<br/>pdf_url<br/>language<br/>is_peer_reviewed<br/>created_at<br/>updated_at"]
        AUTHORS["AUTHORS<br/>PK author_id<br/>full_name<br/>affiliation<br/>country<br/>email<br/>h_index<br/>biography<br/>researcher_url<br/>UK orcid<br/>created_at<br/>updated_at"]
        RESEARCH_FIELDS["RESEARCH_FIELDS<br/>PK field_id<br/>UK field_name<br/>description<br/>FK parent_field_id<br/>created_at"]
        KEYWORDS["KEYWORDS<br/>PK keyword_id<br/>UK keyword<br/>frequency<br/>created_at"]
    end

    subgraph Junctions["Associative tables"]
        PAPER_AUTHORS["PAPER_AUTHORS<br/>PK/FK paper_id<br/>PK/FK author_id<br/>author_order"]
        PAPER_FIELDS["PAPER_FIELDS<br/>PK/FK paper_id<br/>PK/FK field_id<br/>relevance_score"]
        PAPER_KEYWORDS["PAPER_KEYWORDS<br/>PK/FK paper_id<br/>PK/FK keyword_id"]
        CITATIONS["CITATIONS<br/>PK citation_id<br/>FK citing_paper_id<br/>FK cited_paper_id<br/>context"]
    end

    subgraph User_Data["User data"]
        REVIEWS["REVIEWS<br/>PK review_id<br/>FK user_id<br/>FK paper_id<br/>rating<br/>review_text<br/>is_helpful<br/>created_at<br/>updated_at"]
        SAVED_PAPERS["SAVED_PAPERS<br/>PK saved_id<br/>FK user_id<br/>FK paper_id<br/>collection_name<br/>saved_at"]
        FOLLOWED_AUTHORS["FOLLOWED_AUTHORS<br/>PK follow_id<br/>FK user_id<br/>FK author_id<br/>followed_at"]
        SEARCH_HISTORY["SEARCH_HISTORY<br/>PK search_id<br/>FK user_id<br/>search_query<br/>filters_applied<br/>results_count<br/>search_type<br/>searched_at"]
        USER_ACTIVITY["USER_ACTIVITY<br/>PK activity_id<br/>FK user_id<br/>activity_type<br/>FK paper_id<br/>activity_timestamp"]
        AUDIT_LOGS["AUDIT_LOGS<br/>PK log_id<br/>FK user_id<br/>action<br/>table_name<br/>record_id<br/>old_values<br/>new_values<br/>action_timestamp"]
    end

    JOURNALS -->|journal_id| RESEARCH_PAPERS

    RESEARCH_PAPERS -->|paper_id| PAPER_AUTHORS
    AUTHORS -->|author_id| PAPER_AUTHORS

    RESEARCH_PAPERS -->|paper_id| PAPER_FIELDS
    RESEARCH_FIELDS -->|field_id| PAPER_FIELDS
    RESEARCH_FIELDS -->|parent_field_id| RESEARCH_FIELDS

    RESEARCH_PAPERS -->|paper_id| PAPER_KEYWORDS
    KEYWORDS -->|keyword_id| PAPER_KEYWORDS

    RESEARCH_PAPERS -->|citing_paper_id| CITATIONS
    RESEARCH_PAPERS -->|cited_paper_id| CITATIONS

    USERS -->|user_id| REVIEWS
    RESEARCH_PAPERS -->|paper_id| REVIEWS

    USERS -->|user_id| SAVED_PAPERS
    RESEARCH_PAPERS -->|paper_id| SAVED_PAPERS

    USERS -->|user_id| FOLLOWED_AUTHORS
    AUTHORS -->|author_id| FOLLOWED_AUTHORS

    USERS -->|user_id| SEARCH_HISTORY
    USERS -->|user_id| USER_ACTIVITY
    RESEARCH_PAPERS -->|paper_id| USER_ACTIVITY
    USERS -->|user_id| AUDIT_LOGS
```
