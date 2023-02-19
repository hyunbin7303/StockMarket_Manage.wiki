```

CREATE TABLE IF NOT EXISTS Indicators
(
    id integer NOT NULL,
    "Index" character varying(40) COLLATE pg_catalog."default" NOT NULL,
    "Name" character varying(100) COLLATE pg_catalog."default" NOT NULL,
    "Description" character varying(450) COLLATE pg_catalog."default",
    "Country" character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT "Indicators_pkey" PRIMARY KEY (id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS Indicators
    OWNER to postgres;

COMMENT ON TABLE Indicators
    IS 'An economic indicator is a statistic about an economic activity. ';
	
	
	
	
INSERT INTO indicators(id, "Index", "Name", "Description", "Country")
VALUES (1,'CPI', 'Consumer price index', 'A consumer price index is a price index, the price of a weighted average market basket of consumer goods and services purchased by households. ', 'United States');


INSERT INTO indicators(id, "Index", "Name", "Description", "Country")
VALUES (2,'IPI', 'Industrial Production Index', 'The industrial production index (IPI) is a monthly economic indicator measuring real output in the manufacturing, mining, electric, and gas industries, relative to a base year.', 'United States');
	
	
```

