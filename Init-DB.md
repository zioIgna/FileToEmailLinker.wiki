## Execute commands singularly (do not include multiple "BEGIN TRANSACTION" in the same command):

```
CREATE TABLE IF NOT EXISTS "__EFMigrationsHistory" (
    "MigrationId" TEXT NOT NULL CONSTRAINT "PK___EFMigrationsHistory" PRIMARY KEY,
    "ProductVersion" TEXT NOT NULL
);

BEGIN TRANSACTION;

CREATE TABLE "Receiver" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Receiver" PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL,
    "Surname" TEXT NOT NULL,
    "Email" TEXT NOT NULL
);

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20230618173643_InitialCreate', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

ALTER TABLE "Receiver" ADD "MailingPlanId" INTEGER NULL;

CREATE TABLE "FileRef" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_FileRef" PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL
);

CREATE TABLE "Schedulation" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Schedulation" PRIMARY KEY AUTOINCREMENT,
    "Recurrence" INTEGER NOT NULL,
    "Date" TEXT NOT NULL,
    "Time" TEXT NOT NULL
);

CREATE TABLE "MailingPlan" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_MailingPlan" PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL,
    "ActiveState" INTEGER NOT NULL,
    "Text" TEXT NOT NULL,
    "SchedulationId" INTEGER NOT NULL,
    CONSTRAINT "FK_MailingPlan_Schedulation_SchedulationId" FOREIGN KEY ("SchedulationId") REFERENCES "Schedulation" ("Id") ON DELETE CASCADE
);

CREATE TABLE "FileRefMailingPlan" (
    "FileNamesId" INTEGER NOT NULL,
    "MailingPlanListId" INTEGER NOT NULL,
    CONSTRAINT "PK_FileRefMailingPlan" PRIMARY KEY ("FileNamesId", "MailingPlanListId"),
    CONSTRAINT "FK_FileRefMailingPlan_FileRef_FileNamesId" FOREIGN KEY ("FileNamesId") REFERENCES "FileRef" ("Id") ON DELETE CASCADE,
    CONSTRAINT "FK_FileRefMailingPlan_MailingPlan_MailingPlanListId" FOREIGN KEY ("MailingPlanListId") REFERENCES "MailingPlan" ("Id") ON DELETE CASCADE
);

CREATE INDEX "IX_Receiver_MailingPlanId" ON "Receiver" ("MailingPlanId");

CREATE INDEX "IX_FileRefMailingPlan_MailingPlanListId" ON "FileRefMailingPlan" ("MailingPlanListId");

CREATE INDEX "IX_MailingPlan_SchedulationId" ON "MailingPlan" ("SchedulationId");

CREATE TABLE "ef_temp_Receiver" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Receiver" PRIMARY KEY AUTOINCREMENT,
    "Email" TEXT NOT NULL,
    "MailingPlanId" INTEGER NULL,
    "Name" TEXT NOT NULL,
    "Surname" TEXT NOT NULL,
    CONSTRAINT "FK_Receiver_MailingPlan_MailingPlanId" FOREIGN KEY ("MailingPlanId") REFERENCES "MailingPlan" ("Id")
);

INSERT INTO "ef_temp_Receiver" ("Id", "Email", "MailingPlanId", "Name", "Surname")
SELECT "Id", "Email", "MailingPlanId", "Name", "Surname"
FROM "Receiver";

COMMIT;

PRAGMA foreign_keys = 0;

BEGIN TRANSACTION;

DROP TABLE "Receiver";

ALTER TABLE "ef_temp_Receiver" RENAME TO "Receiver";

COMMIT;

PRAGMA foreign_keys = 1;

BEGIN TRANSACTION;

CREATE INDEX "IX_Receiver_MailingPlanId" ON "Receiver" ("MailingPlanId");

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20231216164949_MainClassesAdded', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

ALTER TABLE "Schedulation" ADD "EndDate" TEXT NOT NULL DEFAULT '0001-01-01';

ALTER TABLE "Schedulation" ADD "Name" TEXT NOT NULL DEFAULT '';

ALTER TABLE "Schedulation" ADD "StartDate" TEXT NOT NULL DEFAULT '0001-01-01';

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20231216200544_StartAndEndDateAddedToSchedulationClass', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

DROP TABLE "FileRefMailingPlan";

ALTER TABLE "MailingPlan" ADD "FileStringList" TEXT NOT NULL DEFAULT '';

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240113171841_MailingPlanStringFilesList', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

DROP INDEX "IX_Receiver_MailingPlanId";

CREATE TABLE "MailingPlanReceiver" (
    "MailingPlanListId" INTEGER NOT NULL,
    "ReceiverListId" INTEGER NOT NULL,
    CONSTRAINT "PK_MailingPlanReceiver" PRIMARY KEY ("MailingPlanListId", "ReceiverListId"),
    CONSTRAINT "FK_MailingPlanReceiver_MailingPlan_MailingPlanListId" FOREIGN KEY ("MailingPlanListId") REFERENCES "MailingPlan" ("Id") ON DELETE CASCADE,
    CONSTRAINT "FK_MailingPlanReceiver_Receiver_ReceiverListId" FOREIGN KEY ("ReceiverListId") REFERENCES "Receiver" ("Id") ON DELETE CASCADE
);

CREATE INDEX "IX_MailingPlanReceiver_ReceiverListId" ON "MailingPlanReceiver" ("ReceiverListId");

CREATE TABLE "ef_temp_Receiver" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Receiver" PRIMARY KEY AUTOINCREMENT,
    "Email" TEXT NOT NULL,
    "Name" TEXT NOT NULL,
    "Surname" TEXT NOT NULL
);

INSERT INTO "ef_temp_Receiver" ("Id", "Email", "Name", "Surname")
SELECT "Id", "Email", "Name", "Surname"
FROM "Receiver";

COMMIT;

PRAGMA foreign_keys = 0;

BEGIN TRANSACTION;

DROP TABLE "Receiver";

ALTER TABLE "ef_temp_Receiver" RENAME TO "Receiver";

COMMIT;

PRAGMA foreign_keys = 1;

BEGIN TRANSACTION;

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240114112630_ReceiverCanHaveMultipleMailingPlans', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

ALTER TABLE "MailingPlan" ADD "Subject" TEXT NOT NULL DEFAULT '';

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240114153512_MailPlanHasSubjectField', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

ALTER TABLE "Schedulation" ADD "Friday" INTEGER NOT NULL DEFAULT 0;

ALTER TABLE "Schedulation" ADD "Monday" INTEGER NOT NULL DEFAULT 0;

ALTER TABLE "Schedulation" ADD "Saturday" INTEGER NOT NULL DEFAULT 0;

ALTER TABLE "Schedulation" ADD "Sunday" INTEGER NOT NULL DEFAULT 0;

ALTER TABLE "Schedulation" ADD "Thursday" INTEGER NOT NULL DEFAULT 0;

ALTER TABLE "Schedulation" ADD "Tuesday" INTEGER NOT NULL DEFAULT 0;

ALTER TABLE "Schedulation" ADD "Wednesday" INTEGER NOT NULL DEFAULT 0;

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240120165004_DaysOfWeekAddedToSchedulation', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

CREATE TABLE "ef_temp_Schedulation" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Schedulation" PRIMARY KEY AUTOINCREMENT,
    "Date" TEXT NULL,
    "EndDate" TEXT NOT NULL,
    "Friday" INTEGER NOT NULL,
    "Monday" INTEGER NOT NULL,
    "Name" TEXT NOT NULL,
    "Recurrence" INTEGER NOT NULL,
    "Saturday" INTEGER NOT NULL,
    "StartDate" TEXT NOT NULL,
    "Sunday" INTEGER NOT NULL,
    "Thursday" INTEGER NOT NULL,
    "Time" TEXT NOT NULL,
    "Tuesday" INTEGER NOT NULL,
    "Wednesday" INTEGER NOT NULL
);

INSERT INTO "ef_temp_Schedulation" ("Id", "Date", "EndDate", "Friday", "Monday", "Name", "Recurrence", "Saturday", "StartDate", "Sunday", "Thursday", "Time", "Tuesday", "Wednesday")
SELECT "Id", "Date", "EndDate", "Friday", "Monday", "Name", "Recurrence", "Saturday", "StartDate", "Sunday", "Thursday", "Time", "Tuesday", "Wednesday"
FROM "Schedulation";

COMMIT;

PRAGMA foreign_keys = 0;

BEGIN TRANSACTION;

DROP TABLE "Schedulation";

ALTER TABLE "ef_temp_Schedulation" RENAME TO "Schedulation";

COMMIT;

PRAGMA foreign_keys = 1;

BEGIN TRANSACTION;

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240121171445_SchedulationDateIsNullable', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

DROP TABLE "Schedulation";

DROP INDEX "IX_MailingPlan_SchedulationId";

CREATE TABLE "ef_temp_MailingPlan" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_MailingPlan" PRIMARY KEY AUTOINCREMENT,
    "ActiveState" INTEGER NOT NULL,
    "FileStringList" TEXT NOT NULL,
    "Name" TEXT NOT NULL,
    "SchedulationId" INTEGER NOT NULL,
    "Subject" TEXT NOT NULL,
    "Text" TEXT NOT NULL
);

INSERT INTO "ef_temp_MailingPlan" ("Id", "ActiveState", "FileStringList", "Name", "SchedulationId", "Subject", "Text")
SELECT "Id", "ActiveState", "FileStringList", "Name", "SchedulationId", "Subject", "Text"
FROM "MailingPlan";

COMMIT;

PRAGMA foreign_keys = 0;

BEGIN TRANSACTION;

DROP TABLE "MailingPlan";

ALTER TABLE "ef_temp_MailingPlan" RENAME TO "MailingPlan";

COMMIT;

PRAGMA foreign_keys = 1;

BEGIN TRANSACTION;

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240127113434_SchedulationTableRemoved', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

CREATE TABLE "FixedDatesSchedulation" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_FixedDatesSchedulation" PRIMARY KEY AUTOINCREMENT,
    "DatesList" TEXT NOT NULL,
    "Date" TEXT NULL,
    "Time" TEXT NOT NULL,
    "StartDate" TEXT NOT NULL,
    "EndDate" TEXT NOT NULL,
    "MailingPlanId" INTEGER NOT NULL,
    CONSTRAINT "FK_FixedDatesSchedulation_MailingPlan_MailingPlanId" FOREIGN KEY ("MailingPlanId") REFERENCES "MailingPlan" ("Id") ON DELETE CASCADE
);

CREATE TABLE "MonthlySchedulation" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_MonthlySchedulation" PRIMARY KEY AUTOINCREMENT,
    "One" INTEGER NOT NULL,
    "Two" INTEGER NOT NULL,
    "Three" INTEGER NOT NULL,
    "Four" INTEGER NOT NULL,
    "Five" INTEGER NOT NULL,
    "Six" INTEGER NOT NULL,
    "Seven" INTEGER NOT NULL,
    "Eight" INTEGER NOT NULL,
    "Nine" INTEGER NOT NULL,
    "Ten" INTEGER NOT NULL,
    "Eleven" INTEGER NOT NULL,
    "Twelve" INTEGER NOT NULL,
    "Thirteen" INTEGER NOT NULL,
    "Fourteen" INTEGER NOT NULL,
    "Fifteen" INTEGER NOT NULL,
    "Sixteen" INTEGER NOT NULL,
    "Seventeen" INTEGER NOT NULL,
    "Eighteen" INTEGER NOT NULL,
    "Nineteen" INTEGER NOT NULL,
    "Twenty" INTEGER NOT NULL,
    "Twentyone" INTEGER NOT NULL,
    "Twentytwo" INTEGER NOT NULL,
    "Twentythree" INTEGER NOT NULL,
    "Twentyfour" INTEGER NOT NULL,
    "Twentyfive" INTEGER NOT NULL,
    "Twentysix" INTEGER NOT NULL,
    "Twentyseven" INTEGER NOT NULL,
    "Twentyeight" INTEGER NOT NULL,
    "Twentynine" INTEGER NOT NULL,
    "Thirty" INTEGER NOT NULL,
    "Thirtyone" INTEGER NOT NULL,
    "January" INTEGER NOT NULL,
    "February" INTEGER NOT NULL,
    "March" INTEGER NOT NULL,
    "April" INTEGER NOT NULL,
    "May" INTEGER NOT NULL,
    "June" INTEGER NOT NULL,
    "July" INTEGER NOT NULL,
    "August" INTEGER NOT NULL,
    "September" INTEGER NOT NULL,
    "October" INTEGER NOT NULL,
    "November" INTEGER NOT NULL,
    "December" INTEGER NOT NULL,
    "Date" TEXT NULL,
    "Time" TEXT NOT NULL,
    "StartDate" TEXT NOT NULL,
    "EndDate" TEXT NOT NULL,
    "MailingPlanId" INTEGER NOT NULL,
    CONSTRAINT "FK_MonthlySchedulation_MailingPlan_MailingPlanId" FOREIGN KEY ("MailingPlanId") REFERENCES "MailingPlan" ("Id") ON DELETE CASCADE
);

CREATE TABLE "WeeklySchedulation" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_WeeklySchedulation" PRIMARY KEY AUTOINCREMENT,
    "Monday" INTEGER NOT NULL,
    "Tuesday" INTEGER NOT NULL,
    "Wednesday" INTEGER NOT NULL,
    "Thursday" INTEGER NOT NULL,
    "Friday" INTEGER NOT NULL,
    "Saturday" INTEGER NOT NULL,
    "Sunday" INTEGER NOT NULL,
    "Date" TEXT NULL,
    "Time" TEXT NOT NULL,
    "StartDate" TEXT NOT NULL,
    "EndDate" TEXT NOT NULL,
    "MailingPlanId" INTEGER NOT NULL,
    CONSTRAINT "FK_WeeklySchedulation_MailingPlan_MailingPlanId" FOREIGN KEY ("MailingPlanId") REFERENCES "MailingPlan" ("Id") ON DELETE CASCADE
);

CREATE UNIQUE INDEX "IX_FixedDatesSchedulation_MailingPlanId" ON "FixedDatesSchedulation" ("MailingPlanId");

CREATE UNIQUE INDEX "IX_MonthlySchedulation_MailingPlanId" ON "MonthlySchedulation" ("MailingPlanId");

CREATE UNIQUE INDEX "IX_WeeklySchedulation_MailingPlanId" ON "WeeklySchedulation" ("MailingPlanId");

CREATE TABLE "ef_temp_MailingPlan" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_MailingPlan" PRIMARY KEY AUTOINCREMENT,
    "ActiveState" INTEGER NOT NULL,
    "FileStringList" TEXT NOT NULL,
    "Name" TEXT NOT NULL,
    "Subject" TEXT NOT NULL,
    "Text" TEXT NOT NULL
);

INSERT INTO "ef_temp_MailingPlan" ("Id", "ActiveState", "FileStringList", "Name", "Subject", "Text")
SELECT "Id", "ActiveState", "FileStringList", "Name", "Subject", "Text"
FROM "MailingPlan";

COMMIT;

PRAGMA foreign_keys = 0;

BEGIN TRANSACTION;

DROP TABLE "MailingPlan";

ALTER TABLE "ef_temp_MailingPlan" RENAME TO "MailingPlan";

COMMIT;

PRAGMA foreign_keys = 1;

BEGIN TRANSACTION;

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240127164125_SchedulationEntityTypesAdded', '7.0.12');

COMMIT;

BEGIN TRANSACTION;

DROP INDEX "IX_FixedDatesSchedulation_MailingPlanId";

CREATE TABLE "Alert" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Alert" PRIMARY KEY AUTOINCREMENT,
    "Message" TEXT NOT NULL,
    "DateTime" TEXT NOT NULL,
    "References" TEXT NULL,
    "AlertSeverity" INTEGER NOT NULL,
    "Visualized" INTEGER NOT NULL
);

CREATE INDEX "IX_FixedDatesSchedulation_MailingPlanId" ON "FixedDatesSchedulation" ("MailingPlanId");

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('20240413135121_AlertEntityAdded', '7.0.12');

COMMIT;

```