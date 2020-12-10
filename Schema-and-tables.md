```sql
CREATE SCHEMA imdbdump;

CREATE TABLE imdbdump.name_basics (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "nconst" text NOT NULL,
    "primaryName" text NOT NULL,
    "birthYear" text,
    "deathYear" text,
    "primaryProfession" text,
    "knownForTitles" text
) WITH (oids = false);

CREATE TABLE imdbdump.title_akas (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "titleId" text NOT NULL,
    "ordering" text,
    "title" text,
    "region" text,
    "language" text,
    "types" text,
    "attributes" text,
    "isOriginalTitle" text
) WITH (oids = false);

CREATE TABLE imdbdump.title_basics (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "tconst" text NOT NULL,
    "titleType" text,
    "primaryTitle" text,
    "originalTitle" text,
    "isAdult" bool,
    "startYear" text,
    "endYear" text,
    "runtimeMinutes" text,
    "genres" text
) WITH (oids = false);

CREATE TABLE imdbdump.title_crew (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "tconst" text NOT NULL,
    "directors" text,
    "writers" text
) WITH (oids = false);

CREATE TABLE imdbdump.title_episode (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "tconst" text NOT NULL,
    "parentTconst" text,
    "seasonNumber" text,
    "episodeNumber" text
) WITH (oids = false);

CREATE TABLE imdbdump.title_principals (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "tconst" text NOT NULL,
    "ordering" text,
    "nconst" text,
    "category" text,
    "job" text,
    "characters" text
) WITH (oids = false);

CREATE TABLE imdbdump.title_ratings (
    "id" bigserial NOT NULL UNIQUE PRIMARY KEY,
    "tconst" text NOT NULL,
    "averageRating" text,
    "numVotes" text
) WITH (oids = false);