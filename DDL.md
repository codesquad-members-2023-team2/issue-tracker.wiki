```sql

-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema issue_tracker
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema issue_tracker
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `issue_tracker`;
-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
USE `issue_tracker` ;

-- -----------------------------------------------------
-- Table `issue_tracker`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`user` (
  `user_id` BIGINT(20) NOT NULL AUTO_INCREMENT,
  `login_id` VARCHAR(64) NOT NULL,
  `password` VARCHAR(64) NOT NULL,
  `profle_url` VARCHAR(512) NULL,
  UNIQUE INDEX `login_id_UNIQUE` (`login_id` ASC) VISIBLE,
  PRIMARY KEY (`user_id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`milestone`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`milestone` (
  `miltestone_id` INT NOT NULL,
  `issue_issue_id` BIGINT(20) NOT NULL,
  `milestone_name` VARCHAR(64) NOT NULL,
  `description` VARCHAR(1024) NULL,
  `completed_at` DATETIME NULL,
  `opened` TINYINT(1) NOT NULL DEFAULT 1,
  `deleted` TINYINT(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (`miltestone_id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`issue`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`issue` (
  `issue_id` BIGINT(20) NOT NULL AUTO_INCREMENT,
  `user_user_id` BIGINT(20) NOT NULL,
  `milestone_miltestone_id` INT NOT NULL,
  `title` VARCHAR(64) NOT NULL,
  `content` VARCHAR(4096) NOT NULL,
  `opened` TINYINT(1) NULL DEFAULT 1,
  `created_at` DATETIME NOT NULL,
  `closed_at` DATETIME NULL,
  `deleted_at` DATETIME NULL,
  PRIMARY KEY (`issue_id`),
  INDEX `fk_issue_user_idx` (`user_user_id` ASC) VISIBLE,
  UNIQUE INDEX `user_user_id_UNIQUE` (`user_user_id` ASC) VISIBLE,
  INDEX `fk_issue_milestone1_idx` (`milestone_miltestone_id` ASC) VISIBLE,
  CONSTRAINT `fk_issue_user`
    FOREIGN KEY (`user_user_id`)
    REFERENCES `issue_tracker`.`user` (`user_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issue_milestone1`
    FOREIGN KEY (`milestone_miltestone_id`)
    REFERENCES `issue_tracker`.`milestone` (`miltestone_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`comment` (
  `comment_id` BIGINT(20) NOT NULL AUTO_INCREMENT,
  `user_user_id` BIGINT(20) NOT NULL,
  `issue_issue_id` BIGINT(20) NOT NULL,
  `content` VARCHAR(1024) NULL,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NULL,
  `deleted_at` DATETIME NULL,
  PRIMARY KEY (`comment_id`),
  INDEX `fk_comment_user1_idx` (`user_user_id` ASC) VISIBLE,
  INDEX `fk_comment_issue1_idx` (`issue_issue_id` ASC) VISIBLE,
  CONSTRAINT `fk_comment_user1`
    FOREIGN KEY (`user_user_id`)
    REFERENCES `issue_tracker`.`user` (`user_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_issue1`
    FOREIGN KEY (`issue_issue_id`)
    REFERENCES `issue_tracker`.`issue` (`issue_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`assignee`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`assignee` (
  `issue_issue_id` BIGINT(20) NOT NULL,
  `user_user_id` BIGINT(20) NOT NULL,
  INDEX `fk_assignee_user1_idx` (`user_user_id` ASC) VISIBLE,
  PRIMARY KEY (`issue_issue_id`, `user_user_id`),
  UNIQUE INDEX `user_id_issue_id` (`user_user_id` ASC, `issue_issue_id` ASC) VISIBLE,
  UNIQUE INDEX `issue_id_user_id` (`issue_issue_id` ASC, `user_user_id` ASC) VISIBLE,
  CONSTRAINT `fk_assignee_issue1`
    FOREIGN KEY (`issue_issue_id`)
    REFERENCES `issue_tracker`.`issue` (`issue_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_assignee_user1`
    FOREIGN KEY (`user_user_id`)
    REFERENCES `issue_tracker`.`user` (`user_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`labelList`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`labelList` (
  `label_id` INT NOT NULL AUTO_INCREMENT,
  `label_name` VARCHAR(64) NULL,
  `background_color` CHAR(7) NULL DEFAULT 'FF0000',
  `font_color` CHAR(7) NULL,
  `description` VARCHAR(1024) NULL,
  `deleted` TINYINT(1) NULL DEFAULT 0,
  PRIMARY KEY (`label_id`),
  UNIQUE INDEX `label_name_UNIQUE` (`label_name` ASC) VISIBLE,
  UNIQUE INDEX `color_UNIQUE` (`background_color` ASC) VISIBLE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`label`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`label` (
  `labelList_label_id` INT NOT NULL,
  `issue_issue_id` BIGINT(20) NOT NULL,
  PRIMARY KEY (`labelList_label_id`, `issue_issue_id`),
  INDEX `fk_label_issue1_idx` (`issue_issue_id` ASC) VISIBLE,
  UNIQUE INDEX `label_id_issue_id` (`labelList_label_id` ASC, `issue_issue_id` ASC) VISIBLE,
  UNIQUE INDEX `issue_id_label_id` (`issue_issue_id` ASC, `labelList_label_id` ASC) VISIBLE,
  CONSTRAINT `fk_label_labelList1`
    FOREIGN KEY (`labelList_label_id`)
    REFERENCES `issue_tracker`.`labelList` (`label_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_label_issue1`
    FOREIGN KEY (`issue_issue_id`)
    REFERENCES `issue_tracker`.`issue` (`issue_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`image`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`image` (
  `image_id` BIGINT(20) NOT NULL,
  `issue_issue_id` BIGINT(20) NOT NULL,
  `image_url` VARCHAR(512) NULL,
  PRIMARY KEY (`image_id`),
  INDEX `fk_image_issue1_idx` (`issue_issue_id` ASC) VISIBLE,
  CONSTRAINT `fk_image_issue1`
    FOREIGN KEY (`issue_issue_id`)
    REFERENCES `issue_tracker`.`issue` (`issue_id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

USE `issue_tracker` ;

-- -----------------------------------------------------
-- Placeholder table for view `issue_tracker`.`view1`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`view1` (`id` INT);

-- -----------------------------------------------------
-- View `issue_tracker`.`view1`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `issue_tracker`.`view1`;
USE `issue_tracker`;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;



```