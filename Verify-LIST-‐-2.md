
		HIST2 AS (
            SELECT A.*
                 , SUM(1) OVER(PARTITION BY PARAMETER) HIST_CNT
                 , AVG (VALUE) OVER (PARTITION BY PARAMETER) AS AVG_MU
                 , ABS(VALUE - NVL(LAG(VALUE) OVER (PARTITION BY A.PARAMETER ORDER BY A.SHIP_DATE, A.LOT_NO, A.CYLINDER_NO, A.REMARK3), VALUE)) AS DIFF_VALUE
              FROM HIST1 A
           <if test="mType != 'GAS'">
             WHERE RK = 1
           </if>
        ), EWMA1 AS ( 
                SELECT  A.SEQ,
                        A.SHIP_ID,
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
                        A.BASE_NO,
                        A.VALUE,
                        'N' BLANK,
                        A.SUB_CHART,
                        A.SENSIBILITY,
                        A.USL,
                        A.LSL,
                        CASE WHEN (A.UCL IS NULL OR A.UCL IN (999999,-999999,99999,-99999)) /* 20190717 로직제거  AND (A.LCL IS NULL OR A.LCL IN (999999,-999999,99999,-99999)) */
                                    AND (A.USL IS NOT NULL AND A.USL NOT IN (999999,-999999,99999,-99999)) AND HIST_CNT > 10 THEN 
                                 LEAST(USL, AVG_MU + (SUM(DIFF_VALUE) OVER(PARTITION BY PARAMETER)/(HIST_CNT-1)) * 3 / 1.1283791671)
                            ELSE UCL END AS ORI_UCL,
                        CASE WHEN /* 20190717 로직제거  (A.UCL IS NULL OR A.UCL IN (999999,-999999,99999,-99999)) AND */ (A.LCL IS NULL OR A.LCL IN (999999,-999999,99999,-99999)) 
                                    AND (A.LSL IS NOT NULL AND A.LSL NOT IN (999999,-999999,99999,-99999)) AND HIST_CNT > 10 THEN  
                                 GREATEST(LSL, AVG_MU - (SUM(DIFF_VALUE) OVER(PARTITION BY PARAMETER)/(HIST_CNT-1)) * 3 / 1.1283791671)
                            ELSE LCL END AS ORI_LCL,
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
                        '' STATUS,
                        A.HIST_CNT,
                        MAX(VALUE) OVER(PARTITION BY PARAMETER) ORI_HIST_MAX,
                        MIN(VALUE) OVER(PARTITION BY PARAMETER) ORI_HIST_MIN,
                        A.SPC_RULE1,
                        A.SPC_RULE2,
                        A.SPC_RULE3,
                        A.SPC_RULE4,
                        'N' BLANK_PARAM_OCAP_YN,
                        'N' PRODCT_OCAP_YN
                  FROM HIST2 A
                  UNION ALL
                  SELECT  
                            <if test="@SDPComparator@isEmpty(systemLocale) or systemLocale != 'SAS'">
                                /*+ LEADING(A) INDEX (B IDX_MAT_MATERIAL_UNIT03_NEW) */ 
                            </if>
                            1 SEQ,
                            A.SHIP_ID,
                            A.SHIP_DATE,
                            B.MATERIAL_UNIT_ID,
                            B.MANU_DATE,
                            E.SPEC_ID,
                            E.M_TYPE,
                            E.VENDOR,
                            E.MATERIAL,
                            E.GRADE,
                            E.TYPE,
                            F.PARAMETER,
                            B.LOT_NO,
                            B.CYLINDER_NO,
                            B.REMARK3,
                            DECODE(E.X_AXIS,'REMARK3', B.REMARK3, 'CYLINDER_NO', B.CYLINDER_NO, B.LOT_NO) AS BASE_NO,
                            CASE WHEN REGEXP_INSTR(C.VALUE,'^[+-]'||CHR(63)||'\d*(\.'||CHR(63)||'\d*)$') = 1 AND C.VALUE NOT IN ('+','-','.') THEN TO_NUMBER(C.VALUE) ELSE NULL END VALUE,
                            <if test="@SDPComparator@isEmpty(mode)"> 
                            CASE WHEN REGEXP_INSTR(C.VALUE,'^[+-]'||CHR(63)||'\d*(\.'||CHR(63)||'\d*)$') = 1 AND C.VALUE NOT IN ('+','-','.') THEN 'N'
                                 ELSE DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'N', 'N', 'Y') 
                            END BLANK,
                            </if>
                            <if test="@SDPComparator@isNotEmpty(mode) and mode=='BATCH'"> 
                            CASE WHEN REGEXP_INSTR(C.VALUE,'^[+-]'||CHR(63)||'\d*(\.'||CHR(63)||'\d*)$') = 1 AND C.VALUE NOT IN ('+','-','.') THEN 'N'
                                 ELSE DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'Y', 'Y', 'N') 
                            END BLANK,
                            </if>
                             <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'"> 
                            CASE WHEN REGEXP_INSTR(C.VALUE,'^[+-]'||CHR(63)||'\d*(\.'||CHR(63)||'\d*)$') = 1 AND C.VALUE NOT IN ('+','-','.') THEN 'N'
                                 ELSE DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'Y', 'Y', 'N') 
                            END BLANK,
                            </if>
                            F.SUB_CHART,
                            F.SENSIBILITY,
                            F.USL,
                            F.LSL,
                            DECODE(F.UCL, 999999,-999999, 99999,-999999, F.UCL) ORI_UCL,
                            F.LCL ORI_LCL,
                            F.CL,
                            F.EWMA_UCL,
                            F.EWMA_LCL,
                            F.UWL,
                            F.LWL,
                            A.TOTAL_QTY,
                            A.LOT_COUNT,
                            B.SCOMMENT,
                            A.VENDOR_COMMENT,
                            A.BL_NO,
                            A.PO_NO,
                            A.INVOICE_NO,
                            A.INFILE_DATE,
                            B.RESULT STATUS,
                            0 HIST_CNT,
                            -999999 ORI_HIST_MAX,
                            999999 ORI_HIST_MIN,
                            F.SPC_RULE1,
                            F.SPC_RULE2,
                            F.SPC_RULE3,
                            F.SPC_RULE4,
                            <!--BLANK_PARAM_OCAP_YN 빈경우 SAS 기준  -->
                         <choose>
                           <when test="@SDPComparator@isNotEmpty(systemLocale) and systemLocale.equals('SAS')">                         
                             DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'N', 'N', 'Y') BLANK_PARAM_OCAP_YN,                           
                           </when>
                           <otherwise>                            
                             <if test="@SDPComparator@isEmpty(mode)"> 
                            DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'N', 'N', 'Y') BLANK_PARAM_OCAP_YN,
                             </if>
                             <if test="@SDPComparator@isNotEmpty(mode) and mode=='BATCH'"> 
                            DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'Y', 'Y', 'N') BLANK_PARAM_OCAP_YN,
                             </if>
                             <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'"> 
                            DECODE(NVL(F.BLANK_PARAM_OCAP_YN, 'N'), 'Y', 'Y', 'N') BLANK_PARAM_OCAP_YN,
                             </if>
                           </otherwise>
                          </choose>
                            DECODE(IQC_AUTO_JUDGE, 'Y', NVL(E.PRODCT_OCAP_YN, 'N'), 'N') PRODCT_OCAP_YN
                        FROM MAT_VALUE C,
                            MAT_MATERIAL_UNIT B,
                            MAT_SHIPMENT A,
                            MAT_SPEC_INFO E,
                            MAT_SPEC_DETAIL F
                      WHERE E.M_TYPE    = #{mType}
                        AND B.M_TYPE    = #{mType}
                        AND E.VENDOR    = #{vendor}
                        AND E.MATERIAL  = #{material}
                        AND E.GRADE     = NVL(#{grade}, 'UNKNOWN')
                        AND E.TYPE      = NVL(#{type}, 'UNKNOWN')
                    <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'">      
                        AND A.SHIP_ID    = #{ship_id}
                    </if>
                        AND A.SHIP_ID = B.SHIP_ID
                        AND A.SHIP_DATE = B.SHIP_DATE
                        AND B.SHIP_ID = C.SHIP_ID
                        AND B.SHIP_DATE = C.SHIP_DATE
                        AND B.M_TYPE = C.M_TYPE
                        AND B.MATERIAL_UNIT_ID = C.MATERIAL_UNIT_ID
                        AND E.SPEC_ID = F.SPEC_ID
                        AND E.M_TYPE = A.M_TYPE
                        AND E.VENDOR = A.VENDOR
                        AND E.MATERIAL = A.MATERIAL
                       AND E.GRADE     = NVL(A.GRADE,'UNKNOWN')             
                        AND E.TYPE     = NVL(A.TYPE,'UNKNOWN')                  
                        AND F.PARAMETER = UPPER (C.ITEM_NAME)
                    <if test="@SDPComparator@isEmpty(ship_id)"> 
                        AND B.RESULT IN ('NONE','IQC')
                    </if>
                        AND (C.SUBITEM_NAME = 'AVG' OR C.SUBITEM_NAME IS NULL)
                        AND C.SKIND = 'DA'
                    <if test="@SDPComparator@isNotEmpty(arrParaCOA)">
                        AND F.PARA_COA IN
                            <foreach item="item" index="index" collection="arrParaCOA" open="(" separator="," close=")">
                              #{item}
                            </foreach>
                    </if>    
                    <if test="@SDPComparator@isNotEmpty(mode) and mode=='BATCH'">      
                        AND F.PARA_COA = '0' 
                    </if>
                    <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'">      
                        AND F.PARA_COA = '0' 
                    </if>
        ), 