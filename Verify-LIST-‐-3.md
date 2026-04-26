EWMA2 AS (
            SELECT A.*
                 , MAX(ORI_UCL) OVER (PARTITION BY PARAMETER) AS UCL
                 , MIN(ORI_LCL) OVER (PARTITION BY PARAMETER) AS LCL
                 , MAX(HIST_CNT) OVER (PARTITION BY PARAMETER) AS HIST_COUNT
                 , MAX(ORI_HIST_MAX) OVER (PARTITION BY PARAMETER) AS HIST_MAX
                 , MIN(ORI_HIST_MIN) OVER (PARTITION BY PARAMETER) AS HIST_MIN
                 , ROW_NUMBER () OVER (PARTITION BY PARAMETER, BASE_NO ORDER BY SEQ DESC, SHIP_DATE DESC, SHIP_ID DESC) AS RK
                 , MEDIAN(A.VALUE) OVER (PARTITION BY A.PARAMETER) MEAN
                 , ROW_NUMBER () OVER (PARTITION BY A.PARAMETER ORDER BY A.SEQ DESC, A.SHIP_DATE DESC, A.LOT_NO, A.CYLINDER_NO, A.REMARK3) POINT
              FROM EWMA1 A
        ), EWMA3 AS (  
              SELECT A.SEQ,
            <choose>
                <when test="mType=='WAFER' or mType=='WAFER_300' or mType=='CARRIER_WAFER'">
                 <choose>
					<when test="@SDPComparator@isNotEmpty(systemLocale) and systemLocale.equals('SAS')">
					  A.SHIP_ID,  
					</when>
					<otherwise>
                    'X' SHIP_ID,
                    </otherwise>
                    </choose>
                    A.BL_NO||INVOICE_NO CAL_BL_NO,
                </when>
                <otherwise>
                    A.SHIP_ID,
                    'X' CAL_BL_NO,
                </otherwise>
            </choose>
                    A.SHIP_DATE,
                    A.MATERIAL_UNIT_ID,
                    A.MANU_DATE,
                    A.SPEC_ID,
                    A.M_TYPE,
                    A.VENDOR,
                    A.MATERIAL,
                    A.GRADE,
                    A.TYPE,
                    A.PARAMETER,
                    A.LOT_NO,
                    A.CYLINDER_NO,
                    A.REMARK3,
                    A.BASE_NO ORI_BASE_NO,
                 <choose>
                     <when test="unit == 'LOT_NO'">
                     BASE_NO, 
                     </when>
                     <otherwise>
                     'X' BASE_NO,
                     </otherwise>
                 </choose>
                    A.VALUE,
                    A.BLANK,
                    A.SUB_CHART,
                    A.SENSIBILITY,
                    A.USL,
                    A.LSL,
                    A.UCL,
                    A.LCL,
                    A.CL,
                    A.EWMA_UCL,
                    A.EWMA_LCL,
                    A.UWL,
                    A.LWL,
                    A.TOTAL_QTY,
                    A.LOT_COUNT,
                    A.SCOMMENT,
                    A.VENDOR_COMMENT,
                    A.BL_NO,
                    A.PO_NO,
                    A.INVOICE_NO,
                    A.INFILE_DATE,
                    A.STATUS,
                    A.HIST_COUNT,
                    A.HIST_MAX,
                    A.HIST_MIN,   
            <choose>
                <when test="mType != 'GAS'">
                  AVG (DECODE(RK, 1,A.VALUE, NULL)) OVER (PARTITION BY A.PARAMETER) AS AVG_MU,
                </when>
                <otherwise>
                  AVG (A.VALUE) OVER (PARTITION BY A.PARAMETER) AS AVG_MU,
                </otherwise>
            </choose>
                  ROW_NUMBER() OVER (PARTITION BY A.PARAMETER ORDER BY A.SEQ,A.SHIP_DATE,A.LOT_NO,A.CYLINDER_NO,A.REMARK3) RM
                  , POINT, MEAN, SPC_RULE2, SPC_RULE3, SPC_RULE4
                  <![CDATA[
                  , SUM(CASE WHEN SPC_RULE2 = 1 AND POINT <= 8 AND (MEAN != VALUE) THEN 1 ELSE 0 END) OVER (PARTITION BY A.PARAMETER) AS RULE2_CNT    
                  , SUM(CASE WHEN SPC_RULE3 = 1 AND POINT <= 3 
                                    AND (( USL IS NOT NULL AND USL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND (MEAN + ABS(UCL-MEAN) * (2/3) < VALUE)) 
                                      OR (LSL IS NOT NULL AND LSL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND (MEAN - ABS(LCL-MEAN) * (2/3) > VALUE)))
                            THEN 1 ELSE 0 END) OVER (PARTITION BY A.PARAMETER) AS RULE3_CNT 
                  , SUM(CASE WHEN SPC_RULE4 = 1 AND POINT <= 5 
                                    AND (( USL IS NOT NULL AND USL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND (MEAN + ABS(UCL-MEAN) * (2/3) < VALUE)) 
                                      OR (LSL IS NOT NULL AND LSL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND (MEAN - ABS(LCL-MEAN) * (2/3) > VALUE)))
                            THEN 1 ELSE 0 END) OVER (PARTITION BY A.PARAMETER) AS RULE4_CNT
                  ]]>
                  , A.BLANK_PARAM_OCAP_YN   
                  , A.PRODCT_OCAP_YN              
             FROM EWMA2 A
            <if test="mType != 'GAS'">
            WHERE A.RK = 1 OR A.SEQ = 1
            </if>
            ORDER BY PARAMETER, RM
        )
        <if test="mType!='WAFER' and mType!='WAFER_300' and mType!='CARRIER_WAFER'">
        , EWMA4 AS (  
            SELECT  /*+ MATERIALIZE */ *
              FROM EWMA3 A
              MODEL
            PARTITION BY (PARAMETER)
            DIMENSION BY (RM)
            MEASURES (SEQ, SHIP_ID, SHIP_DATE, MANU_DATE, SPEC_ID, M_TYPE, VENDOR, MATERIAL, GRADE, TYPE, ORI_BASE_NO, BASE_NO 
                     <if test="unit == 'LOT_NO'">, MATERIAL_UNIT_ID</if>
                     , LOT_NO, CYLINDER_NO, REMARK3, VALUE, BLANK, SUB_CHART, SENSIBILITY, USL, LSL, UCL, LCL, CL
                     , EWMA_UCL, EWMA_LCL,UWL, LWL, TOTAL_QTY, LOT_COUNT, SCOMMENT, VENDOR_COMMENT, BL_NO, CAL_BL_NO
                     , PO_NO, INVOICE_NO, INFILE_DATE, STATUS, HIST_COUNT, HIST_MAX, HIST_MIN, AVG_MU, 0 EWMA_VALUE
                     , SPC_RULE2, SPC_RULE3, SPC_RULE4
                     , RULE2_CNT, RULE3_CNT, RULE4_CNT
                     , BLANK_PARAM_OCAP_YN, PRODCT_OCAP_YN 
                     )
            RULES  (
                 EWMA_VALUE[ANY] = 
                    CASE WHEN SUB_CHART[cv()] = '1' THEN
                         CASE WHEN ORI_BASE_NO[cv()] = ORI_BASE_NO[cv()-1] THEN EWMA_VALUE[CV () - 1]
                              ELSE SENSIBILITY[cv()] * (VALUE[cv()]-AVG_MU[cv()]) + (1-SENSIBILITY[cv()]) * NVL(EWMA_VALUE[cv()-1], 0)
                         END      
                         ELSE NULL
                    END)
        )
        </if>
        , J1_LIST AS (
            SELECT A.*
                <![CDATA[
                , CASE WHEN USL IS NOT NULL AND USL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND USL < VALUE THEN 2
                       WHEN LSL IS NOT NULL AND LSL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND LSL > VALUE THEN 1
                       ELSE 0 END OOS
                , CASE WHEN UCL IS NOT NULL AND UCL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND UCL < VALUE THEN 2
                       WHEN LCL IS NOT NULL AND LCL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND LCL > VALUE THEN 1
                       ELSE 0 END OOC
                ]]>
            <choose>
            <when test="mType=='WAFER' or mType=='WAFER_300' or mType=='CARRIER_WAFER'">
                <![CDATA[
                , CASE WHEN SUB_CHART = 1 THEN 0
                       ELSE
                          CASE WHEN UWL IS NOT NULL AND UWL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND UWL < VALUE THEN 2
                               WHEN LWL IS NOT NULL AND LWL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND LWL > VALUE THEN 1
                               ELSE 0 END
                       END OOW 
                ]]>
            </when>
            <otherwise>
                <![CDATA[
                , CASE WHEN SUB_CHART = 1 THEN 
                          CASE WHEN EWMA_UCL IS NOT NULL AND EWMA_UCL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND EWMA_VALUE IS NOT NULL AND EWMA_UCL < EWMA_VALUE THEN 4
                               WHEN EWMA_LCL IS NOT NULL AND EWMA_LCL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND EWMA_VALUE IS NOT NULL AND EWMA_LCL > EWMA_VALUE THEN 3
                               ELSE 0 END
                       ELSE
                          CASE WHEN UWL IS NOT NULL AND UWL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND UWL < VALUE THEN 2
                               WHEN LWL IS NOT NULL AND LWL NOT IN (999999,-999999,99999,-99999) AND VALUE IS NOT NULL AND LWL > VALUE THEN 1
                               ELSE 0 END
                       END OOW 
                ]]>
            </otherwise>
            </choose>
                <![CDATA[
                , CASE WHEN HIST_COUNT > 0 AND HIST_MAX < VALUE THEN 'Y' ELSE 'N' END UP
                , CASE WHEN HIST_COUNT > 0 AND HIST_MIN > VALUE THEN 'Y' ELSE 'N' END DOWN       
                ]]> 
                 <choose>
			   <when test="@SDPComparator@isNotEmpty(systemLocale) and systemLocale.equals('SAS')">
			    /* 20210609-V46341-s.burdoin: Fix ISO False Elapsed lifetime when manu_date is same as current date */
                 , CASE
                   WHEN TRUNC(SYSDATE)=A.MANU_DATE THEN TRUNC(SYSDATE-1)
                   ELSE MIN (MANU_DATE) OVER (PARTITION BY SHIP_ID, BASE_NO, CAL_BL_NO)
                   END MIN_MANU_DATE
			    </when>
			    <otherwise>   
                , MIN(MANU_DATE) OVER (PARTITION BY SHIP_ID, BASE_NO, CAL_BL_NO) MIN_MANU_DATE    
		       </otherwise>          
		       </choose>
                , NVL(DR.PRIO_ORDER_LEVEL, '0') DR
             <choose>
                <when test="mType=='GAS'">
                , CASE WHEN CYL_REG.CYL_REG_CNT > 0 AND DD.CYLINDER_NO IS NULL THEN 'Y'
                       ELSE 'N' 
                  END DD
                , NVL(DD.MADE_DATE_OVER, 'N') DD_MADE_DATE_OVER
                , NVL(DD.TREATMENT_DATE_OVER, 'N') DD_TREATMENT_DATE_OVER
                </when>
                <otherwise>
                , 'N' DD
                , 'N' DD_MADE_DATE_OVER
                , 'N' DD_TREATMENT_DATE_OVER
                </otherwise>
             </choose>
             <choose>
             <when test="mType=='WAFER' or mType=='WAFER_300' or mType=='CARRIER_WAFER'">
              FROM EWMA3 A
             </when>
             <otherwise>
              FROM EWMA4 A
             </otherwise>
             </choose>
              <choose>
             <when test="mType=='WAFER' or mType=='WAFER_300' or mType=='CARRIER_WAFER'">
                 , (
                   SELECT LOT_ID ,NVL (PRIO_ORDER_LEVEL, 'N') PRIO_ORDER_LEVEL
		            FROM(
		                SELECT DISTINCT S.BL_NO AS LOT_ID , PRIO_ORDER_LEVEL
		                         ,ROW_NUMBER () OVER (PARTITION BY LOT_ID
		                               ORDER BY LOT_ID
		                               	     , CASE WHEN PRIO_ORDER_LEVEL = 'A' THEN 1
			                                        WHEN PRIO_ORDER_LEVEL = 'B' THEN 1
			                                        WHEN PRIO_ORDER_LEVEL = 'C' THEN 2
			                                        WHEN PRIO_ORDER_LEVEL = 'T' THEN 2
			                                        WHEN PRIO_ORDER_LEVEL = 'H' THEN 1
			                                        WHEN PRIO_ORDER_LEVEL = 'L' THEN 2
			                                        WHEN PRIO_ORDER_LEVEL = 'M' THEN 2
			                                        WHEN PRIO_ORDER_LEVEL IS NULL THEN 2
			                                        ELSE 2
			                                   END
			                                  , PRIO_ORDER_LEVEL) RN
		                    FROM MAT_MATERIAL_UNIT U ,MAT_WP_PRODCT_DAILY D ,MAT_SHIPMENT S,MAT_SPEC_INFO I
		                  WHERE     D.LOT_ID = U.LOT_NO
		                    AND I.MAT_CODE = D.MATL_ID
                            AND I.M_TYPE = S.M_TYPE
                            AND I.VENDOR = S.VENDOR
                            AND I.MATERIAL = S.MATERIAL
                            AND I.GRADE = NVL(S.GRADE, 'UNKNOWN')
                            AND I.TYPE = NVL(S.TYPE, 'UNKNOWN')
                            AND I.VENDOR_CODE = D.VENDOR_ID
                            AND S.SHIP_ID = U.SHIP_ID
                            AND S.SHIP_DATE = U.SHIP_DATE
                            AND D.CRITR_VER_NO = '3'
                            AND D.DEL_YN = 'N'
		                    AND S.M_TYPE = #{mType}
		                    AND S.VENDOR =  #{vendor}
		                    AND S.MATERIAL = #{material}
		                )
		                WHERE RN=1
                ) DR
             </when>
             <otherwise>
                 , (
                    SELECT LOT_ID, NVL(PRIO_ORDER_LEVEL, 'N') PRIO_ORDER_LEVEL
                    FROM (
                        SELECT LOT_ID
                             , PRIO_ORDER_LEVEL
                             , ROW_NUMBER() OVER(PARTITION BY LOT_ID
                                                 ORDER BY LOT_ID
                                                        , CASE WHEN PRIO_ORDER_LEVEL = 'A' THEN 1
                                                               WHEN PRIO_ORDER_LEVEL = 'B' THEN 1
                                                               WHEN PRIO_ORDER_LEVEL = 'C' THEN 2
                                                               WHEN PRIO_ORDER_LEVEL = 'T' THEN 2
                                                               WHEN PRIO_ORDER_LEVEL = 'H' THEN 1
                                                               WHEN PRIO_ORDER_LEVEL = 'L' THEN 2
                                                               WHEN PRIO_ORDER_LEVEL = 'M' THEN 2
                                                               WHEN PRIO_ORDER_LEVEL IS NULL THEN 2
                                                               ELSE 2
                                                          END
                                                        , PRIO_ORDER_LEVEL ) RN
                                                         
                          FROM MAT_WP_PRODCT_DAILY
                         WHERE CRITR_VER_NO = '3'
                           AND DEL_YN = 'N'
                           AND (VENDOR_ID, MATL_ID) IN (SELECT VENDOR_CODE, MAT_CODE FROM MAT_SPEC_INFO 
                                                         WHERE M_TYPE = #{mType}
                                                           AND VENDOR = #{vendor}
                                                           AND MATERIAL  = #{material}
                                                           AND GRADE = NVL(#{grade}, 'UNKNOWN')
                                                           AND TYPE = NVL(#{type}, 'UNKNOWN') 
                                                       )
            		) WHERE RN = 1
                ) DR
             </otherwise>
             </choose>
            
            <if test="mType=='GAS'">
                ,(
                    SELECT CYLINDER_NO
                         , CASE WHEN (SYSDATE - NVL(MADE_DATE, SYSDATE)) > NVL(MADE_DATE_CL, 9999999) THEN 'Y' ELSE 'N' END AS MADE_DATE_OVER
                         , MADE_DATE, MADE_DATE_CL
                         , CASE WHEN (SYSDATE - NVL(TREATMENT_DATE, SYSDATE)) > NVL(TREATMENT_DATE_CL, 9999999) THEN 'Y' ELSE 'N' END AS TREATMENT_DATE_OVER
                         , TREATMENT_DATE, TREATMENT_DATE_CL
                      FROM MAT_CYLINDER_MNGT
                     WHERE M_TYPE = #{mType}
                       AND VENDOR = #{vendor}
                       AND MATERIAL  = #{material}
                       AND GRADE = NVL(#{grade}, 'UNKNOWN')
                       AND TYPE = NVL(#{type}, 'UNKNOWN')
                       AND USE_YN = 'Y'
                ) DD
                ,(
                    SELECT COUNT(*) AS CYL_REG_CNT
                      FROM MAT_CYLINDER_MNGT
                     WHERE M_TYPE = #{mType}
                       AND VENDOR = #{vendor}
                       AND MATERIAL  = #{material}
                       AND GRADE = NVL(#{grade}, 'UNKNOWN')
                       AND TYPE = NVL(#{type}, 'UNKNOWN')
                       AND USE_YN = 'Y'
                       AND ROWNUM = 1
                ) CYL_REG
            </if>  
             WHERE A.SEQ = 1
               <choose>
                    <when test="mType=='WAFER_300'  or mType=='CARRIER_WAFER' or mType=='WAFER'">
                         AND A.BL_NO = DR.LOT_ID(+)
                    </when>
                    <otherwise>
                         AND A.LOT_NO = DR.LOT_ID(+)
                    </otherwise>
               </choose>
           
            <if test="mType=='GAS'">
                AND A.CYLINDER_NO = DD.CYLINDER_NO(+)
            </if>
        ), 