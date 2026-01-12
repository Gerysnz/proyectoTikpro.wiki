erDiagram

    USERS {
        int User_ID PK
        string User_Name
        string User_Surname
        string Email
        string Password
        string Phone_Number
        int Center_ID FK nullable
    }

    CENTER {
        int Center_ID PK
        string Name
        string Address
        string City
        string Email
        string Phone_Number
        string Type
    }

    COMPANY {
        int Company_ID PK
        string Name
        string CIF_NIF
        string Address
        string Email
        string Phone_Number
        string Sector
    }

    PROJECT {
        int Project_ID PK
        int Company_ID FK nullable
        int Center_ID FK nullable
    }

    MESSAGE {
        int Message_ID PK
        int Remitent_ID FK
        int Destination_ID FK
        string Content
        datetime Created_At
    }

    FAVORITE {
        int User_ID PK, FK
        int Project_ID PK, FK
    }

    CATEGORY {
        int Category_ID PK
        string Name
        int Parent_ID FK nullable
    }

    PROJECT_CATEGORY {
        int Project_ID PK, FK
        int Category_ID PK, FK
    }
